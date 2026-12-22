---
title: Feature Definition
slug: /technical-reference/feature-definition
sidebar_position: 2
---

In the experimentation ecosystem, experiment surfaces are described as features. A feature is an area of code instrumented with telemetry and accessible for remote configuration. It can be as small as a single function or as complex as a whole page. Some examples:

- `aboutwelcome` — the about:welcome page in Desktop
- `homescreen` — the homescreen page in Fenix
- `tabTrayFeature` — the tab tray in Firefox iOS

Features are defined in a manifest file specific to your platform. The manifest declares what variables the feature exposes, how they connect to preferences, and what telemetry the feature records.

## Define your feature

Choose the guide for your platform:

- **Desktop** — add your feature to [`FeatureManifest.yaml`](https://searchfox.org/mozilla-central/source/toolkit/components/nimbus/FeatureManifest.yaml). See the [Desktop Feature Manifest Reference](/platform-guides/desktop/feature-manifest) for the complete schema.
- **Mobile (Android / iOS)** — add your feature to your app's `.fml.yaml` file. See the [Feature Manifest Language (FML) specification](/technical-reference/fml/fml-spec) for the complete schema.
  - [Fenix (Firefox Android)](https://github.com/mozilla-mobile/firefox-android/blob/main/fenix/app/nimbus.fml.yaml)
  - [Focus Android](https://github.com/mozilla-mobile/firefox-android/blob/main/focus-android/app/nimbus.fml.yaml)
  - [Firefox iOS](https://github.com/mozilla-mobile/firefox-ios/blob/main/nimbus.fml.yaml)
  - [Focus iOS](https://github.com/mozilla-mobile/focus-ios/blob/main/nimbus.fml.yaml)
- **Web (Cirrus)** — see the [Cirrus integration guide](/platform-guides/web/integration).

## QA testing your feature

After landing a new feature, it is recommended to go through QA before running experiments or rollouts. This provides an extra layer of stability and can surface limitations early.

- See [Requesting QA](/workflow/qa-requests#field-guidance-functional-feature) for steps on how to file a QA request. Use the `Feature-Configuration` label in Jira. ([Example](https://mozilla-hub.atlassian.net/browse/QA-1785))
- If you have documentation about the feature's configuration, link it to the QA ticket — this helps with test plan and test case creation.

Common questions QA will ask:
- What specific functionality is enabled and how can we see it in action?
- Are there any exposed user preferences in about:preferences?
- If the feature has an exposure event, when does it trigger?
- Does the feature have specific telemetry events and which pipeline (Legacy or Glean)?


## Designing a "Good Feature"

Here are some guidelines for designing a good feature. These are not strict
rules, but should be considered rules of thumb.

1. Avoid repetition

  Avoid cases where a feature contains multiple variables that must be
  internally consistent or updated in lockstep.

  If you cannot avoid this, you can use platform-specific features to enforce
  constraints:

    - **Desktop**: [JSON schema][desktop-schema-validation]
    - **Android**: [FML `StringAlias`][fml-string-alias]

1. Favour enums over mutually exclusive booleans

  If you have mutually-exclusive states, consider representing those states with
  a single enum rather than a number of booleans. Compare:

  ```yaml
  variables:
    isFooKind:
      type: bool
    isBarKind:
      type: bool
    isBazKind:
      type: bool
  ```

  with:

  ```yaml
  variables:
    kind:
      type: string
      enum: [none, foo, bar, baz]
  ```

  The latter is simpler and makes it impossible to represent invalid states.

1. Avoid stringly-typed data where possible

  If you know all the possible values a variable can take use an enum to
  enforce correctness.

1. Declare resusable custom data types

  If you have subsets of feature configuration that share shape (i.e., multiple
  variables in common that have the same types), you should refactor your
  feature to take advantage of data types:

    - **Desktop**: [JSON schema][desktop-schema-validation], e.g.:

    ```json
    {
      "type": "object",
      "properties": {
        "a": { "type": { "$ref": "#/$defs/Foo" } },
        "b": { "type": { "$ref": "#/$defs/Foo" } },
        "c": { "type": { "$ref": "#/$defs/Foo" } }
      },
      "$defs": {
        "Foo": {
          "type": "object",
          "properties": { /* ... */ }
        }
      }
    }
    ```

    - **Android**: [Object types][fml-object-types], e.g.:

    ```yaml
    features:
      myFeature:
        variables:
          a:
            type: Foo
            b:
              type: Foo
            c:
              type: Foo

      objects:
        Foo:
        fields:
          # ...
    ```

1. Use discriminated unions / sum types (*Firefox Desktop only*)

  If your data contains sets of mutually exclusive fields, you can approximate a
  discriminated union via [JSON schema][desktop-schema-validation], e.g.:

  ```json
  {
    "type": "object",
    "oneOf": [
      {
        "properties": {
          "type": {
            "const": "foo"
          },
          "value": { "$ref": "$defs/Foo" }
        },
        "properties": {
          "type": {
            "const": "bar"
          },
          "value": { "$ref": "$defs/Bar" }
        },
        "properties": {
          "type": {
            "const": "baz"
          },
          "value": { "$ref": "$defs/Baz" }
        }
      }
    ],
    "required": ["type"],
    "$defs": {
      "Foo": {
        "type": "object",
        "properties": { /* ... */ }
      },
      "Bar": {
        "type": "object",
        "properties": { /* ... */ }
      },
      "Baz": {
        "type": "object",
        "properties": { /* ... */ }
      },
    }
  }
  ```

[desktop-schema-validation]: /platform-guides/desktop/feature-manifest#schema-validation
[fml-string-alias]: /technical-references/fml/fml-string-alias
[fml-object-types]: /technical-reference/fml/fml-spec#object-types
