# Guides

Practical walkthroughs for key Coraza Kubernetes Operator (CKO) workflows.

## Contents

1. [Installation on Kubernetes with Helm](#installation-on-kubernetes-with-helm)
2. [Installation on OpenShift from OperatorHub](#installation-on-openshift-from-operatorhub)
   - [With the Classic Router](#with-the-classic-router)
   - [With the Gateway API Implementation](#with-the-gateway-api-implementation)
3. [Multiple Gateways with CoreRuleSet](#multiple-gateways-with-coreruleset)
4. [Custom RuleSets](#custom-rulesets)

---

## Installation on Kubernetes with Helm

### Prerequisites

- Kubernetes v1.33+
- Istio installed with a dedicated revision (default: `coraza`)
- Kubernetes Gateway API CRDs installed

```bash
# Install Gateway API CRDs if not already present
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/latest/download/standard-install.yaml
```

### Helm

The Helm chart is the recommended installation method. It installs the CRDs,
the operator deployment, RBAC, and supporting resources in a single operation.

```bash
helm upgrade --install coraza-kubernetes-operator \
  oci://ghcr.io/networking-incubator/charts/coraza-kubernetes-operator \
  --namespace coraza-system \
  --create-namespace
```

Pin to a specific version in production:

```bash
helm upgrade --install coraza-kubernetes-operator \
  oci://ghcr.io/networking-incubator/charts/coraza-kubernetes-operator \
  --version 0.2.0 \
  --namespace coraza-system \
  --create-namespace
```

Verify the operator is running:

```bash
kubectl -n coraza-system get pods
```

### Configuring the Istio Revision

By default, the chart uses the Istio control-plane revision `coraza`. If your
cluster uses a different revision, override it:

```bash
helm upgrade --install coraza-kubernetes-operator \
  oci://ghcr.io/networking-incubator/charts/coraza-kubernetes-operator \
  --namespace coraza-system \
  --create-namespace \
  --set istio.revision=default
```

---

## Installation on OpenShift from OperatorHub

TODO: incomplete, this does not work yet. We still need the following to be resolved:

- <https://github.com/networking-incubator/coraza-kubernetes-operator/issues/175>
- <https://github.com/networking-incubator/coraza-kubernetes-operator/issues/22>

### Prerequisites

- OpenShift Container Platform v4.20+
- Cluster-admin privileges

### Installing from OperatorHub

1. Open the **OpenShift web console** and navigate to **Operators → OperatorHub**.
2. Search for **Coraza Kubernetes Operator**.
3. Click the tile and then **Install**.
4. Choose the desired **Update channel** and **Installation mode** (only cluster-wide is supported at present)
5. Set the **Installed Namespace** to `coraza-system` (create it if needed).
6. Click **Install** and wait for the `InstallPlan` to complete.

The operator will appear under **Operators → Installed Operators** when ready.

### With the Classic Router

On OpenShift, the classic ingress path uses `Route` resources backed by the
HAProxy-based OpenShift Router. CKO attaches to an Istio `IngressGateway` that
receives traffic forwarded from the Router (via a `Route` targeting the
IngressGateway service).

1. **Create a namespace for your workload** (if it does not already exist):

   ```bash
   oc new-project my-app
   ```

2. **Create the Gateway** pointing to the Istio gateway class, with the Istio
   revision label matching your cluster:

   ```yaml
   apiVersion: gateway.networking.k8s.io/v1
   kind: Gateway
   metadata:
     name: coraza-gateway
     namespace: my-app
     labels:
       istio.io/rev: "coraza"
   spec:
     gatewayClassName: istio
     listeners:
       - name: http
         port: 80
         protocol: HTTP
         allowedRoutes:
           namespaces:
             from: All
   ```

3. **Create an OpenShift Route** that targets the Istio IngressGateway service,
   routing external traffic into the gateway:

   ```yaml
   apiVersion: route.openshift.io/v1
   kind: Route
   metadata:
     name: coraza-route
     namespace: my-app
   spec:
     to:
       kind: Service
       name: coraza-gateway-istio
     port:
       targetPort: http
   ```

4. **Deploy your RuleSet and Engine** — the same resources as on plain
   Kubernetes; see [Custom RuleSets](#custom-rulesets) below.

### With the Gateway API Implementation

When using the Kubernetes Gateway API exclusively (no classic Route), the setup
is identical to a standard Kubernetes deployment. The `Gateway` resource is
handled by Istio; OpenShift-specific differences are limited to security
contexts, which the chart handles automatically when `openshift.enabled=true`
is set.

If you installed from OperatorHub, override the Helm values via a
`Subscription` object or a post-install `HelmChartRepository`. For a
Helm-based deployment:

```bash
helm upgrade --install coraza-kubernetes-operator \
  oci://ghcr.io/networking-incubator/charts/coraza-kubernetes-operator \
  --namespace coraza-system \
  --create-namespace \
  -f charts/coraza-kubernetes-operator/examples/openshift-values.yaml
```

The `openshift-values.yaml` sets:

```yaml
openshift:
  enabled: true   # omits runAsUser/fsGroup so OpenShift SCCs control the UID

metrics:
  serviceMonitor:
    enabled: true  # creates a ServiceMonitor for OpenShift Monitoring
```

From there, create a Gateway and proceed exactly as in the Kubernetes guide.

---

## Multiple Gateways with CoreRuleSet

This guide deploys the [OWASP CoreRuleSet (CRS)](https://coreruleset.org/) on
three independent Gateways, each backed by its own Engine but sharing a single
RuleSet.

### 1. Generate CRS ConfigMaps

CKO rules live in ConfigMaps. The repository ships a helper script to convert
CRS rule files into ConfigMaps:

```bash
python3 hack/generate_coreruleset_configmaps.py \
  --rules-dir /path/to/coreruleset/rules \
  --output-dir ./crs-configmaps/
```

Apply the generated ConfigMaps to your target namespace:

```bash
kubectl apply -n my-app -f ./crs-configmaps/
```

> **Note**: Hosting or packaging rule sets is an explicit non-goal of CKO.
> Download the CoreRuleSet from the [official repository](https://github.com/coreruleset/coreruleset).

### 2. Create a Shared RuleSet

A single `RuleSet` aggregates the CRS ConfigMaps in order. All Engines will
reference this RuleSet:

```yaml
apiVersion: waf.k8s.coraza.io/v1alpha1
kind: RuleSet
metadata:
  name: crs-ruleset
  namespace: my-app
spec:
  rules:
    - name: base-rules       # SecRuleEngine On, SecDefaultAction, etc.
    - name: crs-rules-942    # SQLi
    - name: crs-rules-941    # XSS
    # … add further CRS ConfigMaps in order
```

Wait for it to become ready:

```bash
kubectl -n my-app wait ruleset/crs-ruleset --for=condition=Ready --timeout=60s
```

### 3. Deploy Multiple Gateways and Engines

Create a Gateway and a matching Engine for each deployment boundary. Each
Engine targets its own Gateway via `workloadSelector`:

```yaml
# gateway-1.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: gateway-1
  namespace: my-app
  labels:
    istio.io/rev: "coraza"
spec:
  gatewayClassName: istio
  listeners:
    - name: http
      port: 80
      protocol: HTTP
      allowedRoutes:
        namespaces:
          from: All
---
apiVersion: waf.k8s.coraza.io/v1alpha1
kind: Engine
metadata:
  name: engine-1
  namespace: my-app
spec:
  ruleSet:
    name: crs-ruleset
  failurePolicy: fail
  driver:
    istio:
      wasm:
        image: "oci://ghcr.io/networking-incubator/coraza-proxy-wasm:latest"
        mode: gateway
        workloadSelector:
          matchLabels:
            gateway.networking.k8s.io/gateway-name: gateway-1
        ruleSetCacheServer:
          pollIntervalSeconds: 30
```

Repeat for `gateway-2`, `gateway-3`, and so on, changing the Gateway `name`
and the Engine `workloadSelector` label for each.

Apply all resources:

```bash
kubectl apply -n my-app -f gateway-1.yaml -f gateway-2.yaml -f gateway-3.yaml
```

Verify each Engine is ready:

```bash
kubectl -n my-app get engines
```

### 4. Live Rule Updates

`pollIntervalSeconds` controls how often each Engine polls the operator cache
for rule changes. When you update a ConfigMap referenced by the RuleSet and the
RuleSet reconciles successfully, all Engines will pick up the new rules within
`pollIntervalSeconds` seconds — with no Gateway restart required.

---

## Custom RuleSets

Rules are stored in Kubernetes `ConfigMap` resources and referenced by a
`RuleSet` object. Rules use [ModSecurity SecLang](https://github.com/owasp-modsecurity/ModSecurity/wiki/Reference-Manual-(v3.x)) syntax.

### 1. Write Rules in ConfigMaps

Each ConfigMap must contain a `rules` key:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: base-rules
  namespace: my-app
data:
  rules: |
    SecRuleEngine On
    SecRequestBodyAccess On
    SecResponseBodyAccess Off
    SecAuditLog /dev/stdout
    SecAuditLogFormat JSON
    SecAuditEngine RelevantOnly
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: custom-block-rules
  namespace: my-app
data:
  rules: |
    SecRule ARGS "@contains attack" \
      "id:10001,\
      phase:2,\
      deny,\
      status:403,\
      t:none,t:urlDecodeUni,\
      msg:'Custom block rule matched'"
```

### 2. Create a RuleSet

A `RuleSet` references ConfigMaps in the **same namespace**, in evaluation
order:

```yaml
apiVersion: waf.k8s.coraza.io/v1alpha1
kind: RuleSet
metadata:
  name: my-ruleset
  namespace: my-app
spec:
  rules:
    - name: base-rules
    - name: custom-block-rules
```

The operator validates each ConfigMap's rules (SecLang syntax check) before
accepting them into the cache. A validation failure will surface as a `Degraded`
condition on the RuleSet.

Check status:

```bash
kubectl -n my-app describe ruleset my-ruleset
```

### 3. Create an Engine

Attach the RuleSet to a Gateway via an Engine:

```yaml
apiVersion: waf.k8s.coraza.io/v1alpha1
kind: Engine
metadata:
  name: my-engine
  namespace: my-app
spec:
  ruleSet:
    name: my-ruleset
  failurePolicy: fail
  driver:
    istio:
      wasm:
        image: "oci://ghcr.io/networking-incubator/coraza-proxy-wasm:latest"
        mode: gateway
        workloadSelector:
          matchLabels:
            gateway.networking.k8s.io/gateway-name: my-gateway
        ruleSetCacheServer:
          pollIntervalSeconds: 10
```

### 4. Using `@pmFromFile` (Rules with Data Files)

Some rules reference external data files via the `@pmFromFile` operator. Supply
the data as a `Secret` with type `coraza/data`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-rule-data
  namespace: my-app
type: coraza/data
stringData:
  blocked-ips.data: |
    192.168.1.100
    10.0.0.50
```

Reference the Secret in the RuleSet:

```yaml
apiVersion: waf.k8s.coraza.io/v1alpha1
kind: RuleSet
metadata:
  name: my-ruleset
  namespace: my-app
spec:
  rules:
    - name: base-rules
    - name: ip-block-rules   # contains: SecRule REMOTE_ADDR "@pmFromFile blocked-ips.data" ...
  ruleData: my-rule-data
```

### 5. Skipping Per-ConfigMap Validation

By default, CKO validates each ConfigMap's rules individually before caching.
To skip validation for a specific ConfigMap (e.g. rules that are only valid as
part of a set), annotate it:

```yaml
metadata:
  annotations:
    coraza.io/validation: "false"
```

> **Note**: Even with per-ConfigMap validation disabled, the aggregated RuleSet
> is still validated before it is placed into the cache. Invalid aggregated
> rules will still be rejected and reported in the `Degraded` status condition.

### 6. Updating Rules Without Downtime

Edit or replace the ConfigMap content and apply it. The operator detects the
change, re-validates, and updates the cache. Connected Engines poll for the
update within their configured `pollIntervalSeconds` interval — no Engine or
Gateway restart is required.