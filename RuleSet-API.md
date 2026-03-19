# RuleSet API Reference

> **Note**: documentation generated with `crd-gen-docs`

## Packages

- [waf.k8s.coraza.io/v1alpha1](#wafk8scorazaiov1alpha1)

## waf.k8s.coraza.io/v1alpha1

Package v1alpha1 contains API Schema definitions for the waf v1alpha1 API group.

### Resource Types

- [RuleSet](#ruleset)
- [RuleSetList](#rulesetlist)

#### RuleSet

RuleSet represents a set of Web Application Firewall (WAF) rules.

_Appears in:_

- [RuleSetList](#rulesetlist)

| Field | Description | Default | Validation |
| --- | --- | --- | --- |
| `apiVersion` _string_ | `waf.k8s.coraza.io/v1alpha1` | | |
| `kind` _string_ | `RuleSet` | | |
| `kind` _string_ | Kind is a string value representing the REST resource this object represents.<br />Servers may infer this from the endpoint the client submits requests to.<br />Cannot be updated.<br />In CamelCase.<br />More info: <https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#types-kinds> |  | Required: true <br /> |
| `apiVersion` _string_ | APIVersion defines the versioned schema of this representation of an object.<br />Servers should convert recognized schemas to the latest internal value, and<br />may reject unrecognized values.<br />More info: <https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#resources> |  | Required: true <br /> |
| `metadata` _[ObjectMeta](https://kubernetes.io/docs/reference/generated/kubernetes-api/v/#objectmeta-v1-meta)_ | Refer to Kubernetes API documentation for fields of `metadata`. |  | Required: true <br /> |
| `spec` _[RuleSetSpec](#rulesetspec)_ | Spec defines the desired state of RuleSet. |  | Required: \{\} <br /> |
| `status` _[RuleSetStatus](#rulesetstatus)_ | Status defines the observed state of RuleSet. |  | Required: true <br /> |

#### RuleSetCacheServerConfig

RuleSetCacheServerConfig defines the configuration for the RuleSet cache server.

_Appears in:_

- [IstioWasmConfig](#istiowasmconfig)

| Field | Description | Default | Validation |
| --- | --- | --- | --- |
| `pollIntervalSeconds` _integer_ | PollIntervalSeconds specifies how often the WAF should check for<br />configuration updates. The value is specified in seconds.<br />When omitted, this means the user has no opinion and the platform<br />will choose a reasonable default, which is subject to change over time.<br />The current default is 15 seconds. | 15 | Maximum: 3600 <br />Minimum: 1 <br />Required: \{\} <br /> |

#### RuleSetList

RuleSetList contains a list of RuleSet resources.

| Field | Description | Default | Validation |
| --- | --- | --- | --- |
| `apiVersion` _string_ | `waf.k8s.coraza.io/v1alpha1` | | |
| `kind` _string_ | `RuleSetList` | | |
| `kind` _string_ | Kind is a string value representing the REST resource this object represents.<br />Servers may infer this from the endpoint the client submits requests to.<br />Cannot be updated.<br />In CamelCase.<br />More info: <https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#types-kinds> |  | Required: true <br /> |
| `apiVersion` _string_ | APIVersion defines the versioned schema of this representation of an object.<br />Servers should convert recognized schemas to the latest internal value, and<br />may reject unrecognized values.<br />More info: <https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#resources> |  | Required: true <br /> |
| `metadata` _[ListMeta](https://kubernetes.io/docs/reference/generated/kubernetes-api/v/#listmeta-v1-meta)_ | Refer to Kubernetes API documentation for fields of `metadata`. |  | Required: true <br /> |
| `items` _[RuleSet](#ruleset) array_ | Items is the list of RuleSets. |  | Required: \{\} <br /> |

#### RuleSetReference

RuleSetReference is a reference to a RuleSet resource.

_Appears in:_

- [EngineSpec](#enginespec)

| Field | Description | Default | Validation |
| --- | --- | --- | --- |
| `name` _string_ | Name is the name of the RuleSet in the same namespace as the Engine. |  | MinLength: 1 <br />Required: \{\} <br /> |

#### RuleSetSpec

RuleSetSpec defines the desired state of RuleSet.

_Appears in:_

- [RuleSet](#ruleset)

| Field | Description | Default | Validation |
| --- | --- | --- | --- |
| `rules` _[RuleSourceReference](#rulesourcereference) array_ | Rules is an ordered list of references to ConfigMaps that contain the<br />firewall rules to be compiled into a complete set.<br />Each entry refers to a ConfigMap by name in the same namespace as<br />the RuleSet. The ConfigMap must contain a "rules" key. |  | MaxItems: 2048 <br />MinItems: 1 <br />Required: \{\} <br /> |
| `ruleData` _string_ | RuleData contains the name of a secret with the required data for rules.<br />Usually rules that contain the directive '@pmFromFile'.<br />This secret must be created containing the type coraza/data otherwise it will<br />not be watched.<br />Additionally, the secret must contain the name of each file as the key, and the content<br />of the file as the value |  | MinLength: 1 <br />Required: true} <br /> |

#### RuleSetStatus

RuleSetStatus defines the observed state of RuleSet.

_Appears in:_

- [RuleSet](#ruleset)

| Field | Description | Default | Validation |
| --- | --- | --- | --- |
| `conditions` _[Condition](https://kubernetes.io/docs/reference/generated/kubernetes-api/v/#condition-v1-meta) array_ | Conditions represent the current state of the RuleSet resource.<br />Each condition has a unique type and reflects the status of a specific aspect of the resource.<br />Standard condition types include:<br />- "Ready": the RuleSet has been processed and and the rules have been cached<br />- "Progressing": the resource is being created or updated<br />- "Degraded": the resource failed to reach or maintain its desired state<br />The status of each condition is one of True, False, or Unknown. |  | Required: true <br /> |

#### RuleSourceReference

RuleSourceReference is a reference to a ConfigMap that contains WAF rules.

_Appears in:_

- [RuleSetSpec](#rulesetspec)

| Field | Description | Default | Validation |
| --- | --- | --- | --- |
| `name` _string_ | Name is the name of the ConfigMap in the same namespace as the RuleSet. |  | MinLength: 1 <br />Required: true <br /> |