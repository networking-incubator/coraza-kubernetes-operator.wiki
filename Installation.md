## Installation

Make sure you've deployed your supported platform to the cluster (e.g. Istio).

Then, choose one of the following installation methods.

> **Note**: For deploying Istio, we recommend the [Sail Operator].

[Sail Operator]:https://github.com/istio-ecosystem/sail-operator/

### Install with Kustomize

You can install from a specific release (recommended). For example, to deploy release `v0.1.1`:

```console
kubectl apply -f https://github.com/networking-incubator/coraza-kubernetes-operator/releases/download/v0.1.1/crds.yml
kubectl apply -f https://github.com/networking-incubator/coraza-kubernetes-operator/releases/download/v0.1.1/operator.yml
```

Check to make sure the operator starts properly in the `coraza-system` namespace.

To deploy your local development version instead, see
[DEVELOPMENT.md](DEVELOPMENT.md).

### Install with Helm

TODO (see [#20](https://github.com/networking-incubator/coraza-kubernetes-operator/issues/20))

### Install via OperatorHub

TODO (see [#22](https://github.com/networking-incubator/coraza-kubernetes-operator/issues/22))

[TODO]:https://github.com/redhat-openshift-ecosystem/community-operators-prod