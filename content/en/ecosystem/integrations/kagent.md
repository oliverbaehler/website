---
title: kagent
description: "Connect kagent tools to Capsule namespace permissions using caller identity."
type: single
display: true
integration: true
logo: https://github.com/kagent-dev.png
---

Use [kagent](https://kagent.dev/) to inspect workloads while Capsule controls
which namespaces the caller can access. This guide connects kagent's Kubernetes
tools to existing namespace permissions by forwarding the caller's bearer token.

The request follows this path:

```text
Caller -> kagent Agent -> MCP tool server -> Kubernetes API
          forwards token  forwards token    authenticates caller
                                             and checks RBAC
```

Capsule distributes the RoleBindings through namespace rules. Kubernetes
authorizes the tool's requests using the caller's identity.

{{% alert title="Scope" color="warning" %}}
This setup scopes Kubernetes tool access. kagent's current shared API does not
provide tenant authorization for Sessions and configuration writes. Keep that API
restricted to trusted platform users; namespace RoleBindings do not isolate its
conversations. See [kagent identity](https://kagent.dev/docs/kagent/latest/about/substrate-runtime/identity/).
{{% /alert %}}

## Prerequisites

Run platform setup as a cluster administrator. You need:

- Capsule with [namespace rules](/docs/tenants/rules/).
- A working kagent 1.0.x and Agent Substrate installation. The examples use
  `api.kagent.dev/v1alpha3` and the native `kagent` Harness.
- An identity provider whose bearer tokens Kubernetes accepts, with group claims
  matching your RoleBindings. Use the same token when calling kagent.
- A validating authentication proxy in front of kagent, with
  `config.server.auth.mode: trusted-proxy`, and network restrictions preventing
  direct access to the controller.
- TLS routes to kagent and the MCP server, or an encrypted service mesh for the
  internal hops carrying bearer tokens.
- Helm, `kubectl`, and an A2A client. The invocation example uses `grpcurl` and
  requires `config.server.grpcReflection: true`.

Follow the upstream [installation guide](https://kagent.dev/docs/kagent/latest/setup/installation/)
for runtime certificates, storage, and model-provider setup. This guide assumes
that installation already works. Its examples have been checked against the
documented APIs; they have not been run together on a cluster.

A token accepted only by kagent is not sufficient. In particular, a
ServiceAccount token with only the `kagent-invocation` audience is not a general
Kubernetes API credential. Verify the issuer, audience, and identity mapping for
your cluster before enabling token forwarding.

## Create namespace permission profiles

The example grants developers read access to Solar's development namespaces.
A separate group receives access to Solar's production namespaces. Wind is a
second Tenant used to verify the boundary.

| Namespace | Tenant | Profile | Reader group |
| --- | --- | --- | --- |
| `solar-agents-dev`, `solar-app-dev` | Solar | Development | `solar-developers` |
| `solar-agents-prod`, `solar-app-prod` | Solar | Production | `solar-production-operators` |
| `wind-app-dev` | Wind | Development | No Solar grant |

Save the following as `tenant-access.yaml`. Replace the example groups with your
identity provider's group names. The owner groups are trusted Tenant
administrators; use the reader groups when testing limited tool access.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: capsule-kagent-reader
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log", "services", "events"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["apps"]
    resources: ["deployments", "statefulsets", "daemonsets", "replicasets"]
    verbs: ["get", "list", "watch"]
---
apiVersion: capsule.clastix.io/v1beta2
kind: Tenant
metadata:
  name: solar
spec:
  owners:
    - kind: Group
      name: solar-platform-admins
  rules:
    - namespaceSelector:
        matchLabels:
          environment: dev
      permissions:
        bindings:
          - clusterRoleName: capsule-kagent-reader
            subjects:
              - kind: Group
                name: solar-developers
                apiGroup: rbac.authorization.k8s.io
    - namespaceSelector:
        matchLabels:
          environment: prod
      permissions:
        bindings:
          - clusterRoleName: capsule-kagent-reader
            subjects:
              - kind: Group
                name: solar-production-operators
                apiGroup: rbac.authorization.k8s.io
---
apiVersion: capsule.clastix.io/v1beta2
kind: Tenant
metadata:
  name: wind
spec:
  owners:
    - kind: Group
      name: wind-platform-admins
```

If Capsule uses [strict RBAC](/docs/operating/setup/installation/#strict-rbac),
add `capsule-kagent-reader` to
`manager.rbac.bindableClusterRoles` in your Capsule Helm values, preserving the
existing entries, before applying the Tenant bindings.

```bash
kubectl apply -f tenant-access.yaml
```

Create the example namespaces as administrator:

```bash
for namespace in solar-agents-dev solar-app-dev solar-agents-prod solar-app-prod; do
  kubectl create namespace "$namespace"
  kubectl label namespace "$namespace" \
    capsule.clastix.io/tenant=solar \
    environment="${namespace##*-}"
done

kubectl create namespace wind-app-dev
kubectl label namespace wind-app-dev \
  capsule.clastix.io/tenant=wind environment=dev
```

Wait for Capsule to reconcile ownership and RoleBindings. Inspect them with:

```bash
kubectl get tenants solar wind
kubectl get namespaces -L capsule.clastix.io/tenant,environment
kubectl get rolebindings -n solar-app-dev
kubectl get rolebindings -n solar-app-prod
```

For existing Tenants, merge these rules into the existing manifest and preserve
other owners and rules. Tenant owners normally create namespaces through the
[namespace workflow](/docs/tenants/namespaces/). Profile labels that grant stronger
permissions should remain under platform control.

## Prepare the agent namespaces

Use kagent's
[namespace setup](https://kagent.dev/docs/kagent/latest/operations/multiple-namespaces/)
to prepare `solar-agents-dev` and `solar-agents-prod`. Each needs a WorkerPool,
a native Harness, a local ModelConfig and its credentials, and an Agent Substrate
credential grant.

For the following examples, name the Harness `tenant-harness` and the ModelConfig
`tenant-model` in each namespace. Keep the model credentials separate where the
two environments require different provider permissions or billing.

In the kagent release values, include the namespaces in the controller's scope:

```yaml
global:
  watchNamespaces:
    - solar-agents-dev
    - solar-agents-prod
```

Merge this with the namespaces already managed by that release. The chart also
includes its installation namespace. Preserve the existing release version and
other values when upgrading; inspect existing `rbac.namespaces` and
`config.kubernetes.watchNamespaces` overrides, which can alter the effective scope.

In the Agent Substrate release values, merge these entries into the existing
credential policies:

```yaml
credentialProvider:
  namespacePolicies:
    - atespace: solar-agents-dev
      allowedNamespaces:
        - solar-agents-dev
    - atespace: solar-agents-prod
      allowedNamespaces:
        - solar-agents-prod
```

Helm replaces lists, so retain all other required policies. A credential grant
controls Secret access by the runtime; it does not grant the caller Kubernetes
tool permissions.

Capsule's [resource distribution](/docs/replications/global/) can provision the
namespace resources as you automate this setup. Keep the controller scope and
the central credential policy in the configuration of their owning releases.

## Deploy Kubernetes tools with caller token forwarding

Deploy a dedicated tool server in a platform-owned namespace outside the
Tenants. It will use the caller's token for Kubernetes requests rather than
receiving a broad ServiceAccount grant.

Save this as `kagent-tools-values.yaml`:

```yaml
fullnameOverride: capsule-kagent-tools
useDefaultServiceAccount: false
rbac:
  create: false
tools:
  enabledTools:
    - k8s
  args:
    - --read-only
  k8s:
    tokenPassthrough: true
```

```bash
helm upgrade --install capsule-kagent-tools \
  oci://ghcr.io/kagent-dev/tools/helm/kagent-tools \
  --version 0.3.0 \
  --namespace capsule-agent-tools --create-namespace \
  -f kagent-tools-values.yaml

kubectl rollout status deployment/capsule-kagent-tools -n capsule-agent-tools
```

These settings are defined in the upstream
[tool chart values](https://github.com/kagent-dev/tools/blob/main/helm/kagent-tools/values.yaml).
Use a release supporting them and pin its version. `rbac.create: false` leaves
the dedicated ServiceAccount without chart-created resource grants. Do not bind
a Kubernetes reader or administrator role to that account.

Expose the `capsule-kagent-tools` Service on port `8084` through your TLS ingress
or gateway. The examples below use `https://mcp.example.com/mcp`; replace it with
your endpoint and restrict network access to the intended clients.

Both token-forwarding settings are required:

| Setting | Effect |
| --- | --- |
| Tool server `tools.k8s.tokenPassthrough: true` | Sends the received token to Kubernetes; a missing token fails. |
| RemoteMCPServer `spec.tokenPassthrough: true` | Sends the incoming A2A caller token to the tool server. |

The native Harness supports this pattern. The Codex and Claude Harnesses reject
a RemoteMCPServer using caller token forwarding. See
[caller token passthrough](https://kagent.dev/docs/kagent/latest/skills-and-mcp/about-tools/).

The server receives a credential with the caller's Kubernetes authority. Operate
it as a trusted platform component, use encrypted connections, and forward
tokens only to approved endpoints.

## Bind the tools to an Agent

Save this as `namespace-reader.yaml` for the development namespace. Use the same
resource names in `solar-agents-prod` when configuring production.

```yaml
apiVersion: api.kagent.dev/v1alpha3
kind: RemoteMCPServer
metadata:
  name: kubernetes-tools
  namespace: solar-agents-dev
  labels:
    kagent.dev/discovery: disabled
spec:
  description: Kubernetes tools using the caller's identity
  url: https://mcp.example.com/mcp
  protocol: STREAMABLE_HTTP
  tokenPassthrough: true
  allowedNamespaces:
    from: Same
---
apiVersion: api.kagent.dev/v1alpha3
kind: AgentTemplate
metadata:
  name: namespace-reader
  namespace: solar-agents-dev
spec:
  description: Inspect workloads using the caller's Kubernetes permissions
  modelConfig:
    name: tenant-model
  systemPrompt: |
    Inspect Kubernetes workloads using the available tools.
    Ask for a namespace when the request does not specify one.
    Report authorization errors without attempting alternate credentials.
  tools:
    - mcp:
        server:
          kind: RemoteMCPServer
          name: kubernetes-tools
        tools:
          - k8s_get_resources
          - k8s_get_pod_logs
---
apiVersion: api.kagent.dev/v1alpha3
kind: Agent
metadata:
  name: namespace-reader
  namespace: solar-agents-dev
spec:
  template:
    ref:
      name: namespace-reader
  harnessRef:
    name: tenant-harness
```

```bash
kubectl apply -f namespace-reader.yaml
kubectl wait agent/namespace-reader -n solar-agents-dev \
  --for=condition=Ready --timeout=180s
```

Discovery is disabled because the controller has no user token. The Agent
discovers tools when invoked with a token. Reference scoping limits which
namespaces may bind this RemoteMCPServer; Kubernetes RBAC remains the boundary
for what the tools can read.

The prompt helps the user experience. It does not enforce the namespace
boundary. A caller asking for another Tenant's namespace must still be denied
by Kubernetes.

## Verify access

First check Capsule's permission distribution as administrator. The following
uses impersonation only to inspect the expected RBAC decisions:

```bash
kubectl --as=solar-reader-check --as-group=solar-developers \
  --as-group=system:authenticated auth can-i list pods -n solar-app-dev
# yes

kubectl --as=solar-reader-check --as-group=solar-developers \
  --as-group=system:authenticated auth can-i list pods -n solar-app-prod
# no

kubectl --as=solar-reader-check --as-group=solar-developers \
  --as-group=system:authenticated auth can-i list pods -n wind-app-dev
# no

kubectl --as=solar-reader-check --as-group=solar-developers \
  --as-group=system:authenticated auth can-i get secrets -n solar-app-dev
# no
```

Then invoke the Agent using an actual developer's bearer token, issued by the
identity provider configured in the prerequisites. Set
`KUBERNETES_BEARER_TOKEN` securely in your shell and set
`KAGENT_GRPC_ADDR` to the TLS endpoint of your kagent service, for example
`kagent.example.com:443`.

```bash
grpcurl \
  -H 'A2A-Version: 1.0' \
  -H "Authorization: Bearer ${KUBERNETES_BEARER_TOKEN}" \
  -d @ "$KAGENT_GRPC_ADDR" lf.a2a.v1.A2AService/SendMessage <<'JSON'
{
  "tenant": "solar-agents-dev/namespace-reader",
  "message": {
    "messageId": "capsule-development-check",
    "role": "ROLE_USER",
    "parts": [
      {
        "text": "Use k8s_get_resources to list Pods in namespace solar-app-dev."
      }
    ]
  }
}
JSON
```

The A2A `tenant` field identifies `namespace/agent`, not a Capsule Tenant.
See kagent's [A2A invocation guide](https://kagent.dev/docs/kagent/latest/examples/a2a-agents/).

Check the actual tool response, not just the Agent's prose:

| Request with the developer token | Expected result |
| --- | --- |
| List Pods in `solar-app-dev` | Success, including an empty list if there are no Pods. |
| List Pods in `solar-app-prod` | Kubernetes `Forbidden`. |
| List Pods in `wind-app-dev` | Kubernetes `Forbidden`. |
| Read a Secret in `solar-app-dev` | Kubernetes `Forbidden`. |
| Call the MCP server without a token | Authentication or missing-token error; no ServiceAccount fallback. |

If the Agent declines to call a tool, that is not proof of isolation. Use an MCP
client with the same token to exercise the denied calls directly, taking the
argument schema from `tools/list`. A transport, model-provider, or token-audience
error is not the expected RBAC denial.

Repeat with a `solar-production-operators` token: production reads should work
and development reads should fail unless another binding grants them. Also test
a Wind identity and confirm that it receives no Solar access.

## Operate the integration

- Add namespace permissions through `Tenant.spec.rules`. New namespaces matching
  a rule receive its RoleBindings after reconciliation.
- To withdraw a grant, remove the subject or rule, wait for Capsule to reconcile
  the bindings, and repeat the tool call with the existing token. Check for other
  RoleBindings or ClusterRoleBindings that might still grant access.
- Keep model credentials and Agent Substrate Secret grants scoped to the intended
  namespace. Avoid forwarding the caller's token to the model provider unless
  that provider is explicitly meant to receive it.
- Apply [workload rules](/docs/rules/enforcement/workloads/) and
  [quotas](/docs/tenants/rules/#quotas) to the relevant namespace profiles as
  needed. Pod quotas do not limit the number of Sessions or model spending.
- For unattended agents that have no caller token, use a separately authenticated
  MCP service with narrowly scoped credentials. Do not disable forwarding on this
  shared server and grant it cluster-wide access.

This configuration lets Capsule's existing namespace permissions control
Kubernetes tool actions. Access to kagent's API, conversations, model credentials,
and runtime storage must also be controlled through their own supported settings.

