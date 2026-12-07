# PharmaObservatory::Whoami200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **ok** | **Boolean** |  |  |
| **sub** | **String** |  |  |
| **roles** | **Array&lt;String&gt;** |  |  |
| **name** | **Object** |  | [optional] |
| **email** | **Object** |  | [optional] |
| **organization** | **Object** |  | [optional] |
| **plan** | **Object** |  | [optional] |
| **limits** | [**Whoami200ResponseLimits**](Whoami200ResponseLimits.md) |  | [optional] |
| **quota** | [**Whoami200ResponseQuota**](Whoami200ResponseQuota.md) |  | [optional] |

## Example

```ruby
require 'pharmaobservatory'

instance = PharmaObservatory::Whoami200Response.new(
  ok: null,
  sub: null,
  roles: null,
  name: null,
  email: null,
  organization: null,
  plan: null,
  limits: null,
  quota: null
)
```

