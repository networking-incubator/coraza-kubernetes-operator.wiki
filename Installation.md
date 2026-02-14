## Installation

Make sure you've deployed your supported platform to the cluster (e.g. Istio).

> **Note**: For deploying Istio, we recommend the [Sail Operator].

Then, choose one of the following installation methods.

> **Note**: If you're looking to install a local development
> build, see [DEVELOPMENT.md] instead.

[Sail Operator]:https://github.com/istio-ecosystem/sail-operator/
[DEVELOPMENT.MD]:https://github.com/networking-incubator/coraza-kubernetes-operator/blob/main/DEVELOPMENT.md

### Install with Kustomize

You can install from a specific release (recommended). For example, to deploy release `v0.1.1`:

```console
kubectl apply -f https://github.com/networking-incubator/coraza-kubernetes-operator/releases/download/v0.1.1/crds.yml
kubectl apply -f https://github.com/networking-incubator/coraza-kubernetes-operator/releases/download/v0.1.1/operator.yml
```

Check to make sure the operator starts properly in the `coraza-system` namespace.

### Install with Helm

TODO (see [#20](https://github.com/networking-incubator/coraza-kubernetes-operator/issues/20))

### Install via OperatorHub

TODO (see [#22](https://github.com/networking-incubator/coraza-kubernetes-operator/issues/22))

[TODO]:https://github.com/redhat-openshift-ecosystem/community-operators-prod