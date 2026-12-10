# Table of contents

* [App Gateway](README.md)
* [Lifecycle calls](lifecycle-calls/README.md)
* [Person sign-in](person-sign-in.md)
* [Access checks](access-checks.md)
* [API reference](api-reference/README.md)
  * ```yaml
    props:
      models: true
    type: builtin:openapi
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: app-gateway
    ```
