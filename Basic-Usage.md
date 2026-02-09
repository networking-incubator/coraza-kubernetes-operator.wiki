## Basic Usage

At a high level, basic usage consists of deploying `RuleSets` and attaching them to `Engines` to have those rules enforced.

`RuleSets` organize all your rules into a set that can be enforced by an `Engine`.

> **Note**: Only `ConfigMaps` are supported for rules currently.

Once your `RuleSet` is deployed you can deploy an `Engine` and associate it with that `RuleSet`.

> **Note**: Currently can only target an Istio `Gateway` resource.

You can find examples of `RuleSets` and `Engines` in `config/samples/`.