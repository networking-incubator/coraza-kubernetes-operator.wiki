> **Note**: documentation generated with `crd-gen-docs`

## Packages

- [waf.k8s.coraza.io/v1alpha1](#wafk8scorazaiov1alpha1)

## waf.k8s.coraza.io/v1alpha1

Package v1alpha1 contains API Schema definitions for the waf v1alpha1 API group.

### Resource Types

- [Engine](#engine)
- [EngineList](#enginelist)

#### DriverConfig

DriverConfig defines the driver configuration for the Engine.

Exactly one driver must be specified.

_Appears in:_

- [EngineSpec](#enginespec)

| Field | Description | Default | Validation |
| --- | --- | --- | --- |
| `istio` _[IstioDriverConfig](#istiodriverconfig)_ | Istio configures the Engine to integrate with Istio service mesh. |  | Required: true <br /> |

#### Engine

Engine represents an instance of a Web Application Firewall (WAF) engine.

_Appears in:_

- [EngineList](#enginelist)

| Field | Description | Default | Validation |
| --- | --- | --- | --- |
| `apiVersion` _string_ | `waf.k8s.coraza.io/v1alpha1` | | |
| `kind` _string_ | `Engine` | | |
| `kind` _string_ | Kind is a string value representing the REST resource this object represents.<br />Servers may infer this from the endpoint the client submits requests to.<br />Cannot be updated.<br />In CamelCase.<br />More info: <https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#types-kinds> |  | Required: true <br /> |
| `apiVersion` _string_ | APIVersion defines the versioned schema of this representation of an object.<br />Servers should convert recognized schemas to the latest internal value, and<br />may reject unrecognized values.<br />More info: <https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#resources> |  | Required: true <br /> |
| `metadata` _[ObjectMeta](https://kubernetes.io/docs/reference/generated/kubernetes-api/v/#objectmeta-v1-meta)_ | Refer to Kubernetes API documentation for fields of `metadata`. |  | Required: true <br /> |
| `spec` _[EngineSpec](#enginespec)_ | Spec defines the desired state of Engine. |  | Required: \{\} <br /> |
| `status` _[EngineStatus](#enginestatus)_ | Status defines the observed state of Engine. |  | Required: true <br /> |

#### EngineList

EngineList contains a list of Engine resources.

| Field | Description | Default | Validation |
| --- | --- | --- | --- |
| `apiVersion` _string_ | `waf.k8s.coraza.io/v1alpha1` | | |
| `kind` _string_ | `EngineList` | | |
| `kind` _string_ | Kind is a string value representing the REST resource this object represents.<br />Servers may infer this from the endpoint the client submits requests to.<br />Cannot be updated.<br />In CamelCase.<br />More info: <https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#types-kinds> |  | Required: true <br /> |
| `apiVersion` _string_ | APIVersion defines the versioned schema of this representation of an object.<br />Servers should convert recognized schemas to the latest internal value, and<br />may reject unrecognized values.<br />More info: <https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#resources> |  | Required: true <br /> |
| `metadata` _[ListMeta](https://kubernetes.io/docs/reference/generated/kubernetes-api/v/#listmeta-v1-meta)_ | Refer to Kubernetes API documentation for fields of `metadata`. |  | Required: true <br /> |
| `items` _[Engine](#engine) array_ | Items is the list of Engines. |  | Required: \{\} <br /> |

#### EngineSpec

EngineSpec defines the desired state of an Engine.

_Appears in:_

- [Engine](#engine)

| Field | Description | Default | Validation |
| --- | --- | --- | --- |
| `ruleSet` _[RuleSetReference](#rulesetreference)_ | RuleSet specifies the RuleSet resource that will be used to load rules<br />into the Engine. The referenced RuleSet must be in the same namespace<br />as the Engine. |  | Required: \{\} <br /> |
| `driver` _[DriverConfig](#driverconfig)_ | Driver specifies the driver configuration for the engine. This<br />determines how the WAF engine will be deployed and integrated with some<br />implementation. Currently only supports Istio ingress Gateways. |  | Required: \{\} <br /> |
| `failurePolicy` _[FailurePolicy](#failurepolicy)_ | FailurePolicy determines the behavior when the WAF is not ready or<br />encounters errors. Valid values are:<br />- "Fail": Block traffic when the WAF is not ready or encounters errors<br />- "Allow": Allow traffic through when the WAF is not ready or encounters errors<br />When omitted, this means the user has no opinion and the platform<br />will choose a reasonable default, which is subject to change over time.<br />The current default is fail. | fail | Enum: [fail allow] <br />Required: \{\} <br /> |

#### EngineStatus

EngineStatus defines the observed state of Engine.

_Appears in:_

- [Engine](#engine)

| Field | Description | Default | Validation |
| --- | --- | --- | --- |
| `conditions` _[Condition](https://kubernetes.io/docs/reference/generated/kubernetes-api/v/#condition-v1-meta) array_ | Conditions represent the current state of the Engine resource.<br />Each condition has a unique type and reflects the status of a specific<br />aspect of the resource.<br />Standard condition types include:<br />- "Ready": the engine has been successfully deployed and is operational<br />- "Progressing": the resource is being created or updated<br />- "Degraded": the resource failed to reach or maintain its desired state<br />The status of each condition is one of True, False, or Unknown. |  | Required: true <br /> |
| `gateways` _[GatewayReference](#gatewayreference) array_ | Gateways is the list of Gateways in the same namespace that match<br />the Engine's workload selector. |  | Required: true <br /> |

#### FailurePolicy

_Underlying type:_ _string_

FailurePolicy describes the failure policy for the Engine.

_Validation:_

- Enum: [fail allow]

_Appears in:_

- [EngineSpec](#enginespec)

| Field | Description |
| --- | --- |
| `fail` | FailurePolicyFail blocks traffic when the Engine is not ready or encounters<br />errors.<br /> |
| `allow` | FailurePolicyAllow allows traffic through when the Engine is not ready or<br />encounters errors.<br /> |

#### GatewayReference

GatewayReference is a reference to a Gateway resource in the same namespace
as the Engine.

_Appears in:_

- [EngineStatus](#enginestatus)

| Field | Description | Default | Validation |
| --- | --- | --- | --- |
| `name` _string_ | Name is the name of the Gateway in the same namespace as the Engine. |  | MinLength: 1 <br />Required: \{\} <br /> |

#### IstioDriverConfig

IstioDriverConfig defines Istio-specific integration mechanisms that will be
used to deploy and manage the Engine with Istio.

Exactly one mode must be specified.

_Appears in:_

- [DriverConfig](#driverconfig)

| Field | Description | Default | Validation |
| --- | --- | --- | --- |
| `wasm` _[IstioWasmConfig](#istiowasmconfig)_ | Wasm configures the Engine to be deployed as a WebAssembly plugin. |  | Required: true <br /> |

#### IstioIntegrationMode

_Underlying type:_ _string_

IstioIntegrationMode specifies what mechanism will be used to integrate the
WAF with Istio.

_Validation:_

- Enum: [gateway]

_Appears in:_

- [IstioIntegrationConfig](#istiointegrationconfig)
- [IstioWasmConfig](#istiowasmconfig)

| Field | Description |
| --- | --- |
| `gateway` | IstioIntegrationModeGateway applies the filter at the Gateway level.<br /> |

#### IstioWasmConfig

IstioWasmConfig defines configuration for deploying the Engine as a WASM
plugin with Istio.

_Appears in:_

- [IstioDriverConfig](#istiodriverconfig)

| Field | Description | Default | Validation |
| --- | --- | --- | --- |
| `mode` _[IstioIntegrationMode](#istiointegrationmode)_ | Mode specifies what mechanism will be used to integrate the WAF with<br />Istio.<br />Currently only supports "Gateway" mode, utilizing Gateway API resources. | gateway | Enum: [gateway] <br />Required: \{\} <br /> |
| `workloadSelector` _[LabelSelector](https://kubernetes.io/docs/reference/generated/kubernetes-api/v/#labelselector-v1-meta)_ | WorkloadSelector specifies the selection criteria for attaching the WAF to<br />Istio resources. |  | Required: true <br /> |
| `image` _string_ | Image is the OCI image reference for the Coraza WASM plugin. |  | MaxLength: 1024 <br />MinLength: 1 <br />Pattern: `^oci://` <br />Required: \{\} <br /> |
| `ruleSetCacheServer` _[RuleSetCacheServerConfig](#rulesetcacheserverconfig)_ | RuleSetCacheServer contains configuration for the ruleset cache server.<br />When omitted, no cache server will be used and no rulesets will be<br />dynamically loaded. This implies that your Engine will be deployed with<br />all rules statically embedded. |  | Required: true <br /> |