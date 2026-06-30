
# Links 15

*This model accepts additional fields of type Object.*

## Structure

`Links15`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mself` | [`Self`](../../doc/models/self.md) | Optional | - |
| `update_agreement` | [`UpdateAgreement`](../../doc/models/update-agreement.md) | Optional | - |
| `revoke_agreement` | [`RevokeAgreement`](../../doc/models/revoke-agreement.md) | Optional | - |
| `status` | [`Status`](../../doc/models/status.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
links15 = Links15.new(
  mself: Self.new(
    href: 'href0',
    method: 'method8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  update_agreement: UpdateAgreement.new(
    href: 'href0',
    method: 'method8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  revoke_agreement: RevokeAgreement.new(
    href: 'href8',
    method: 'method0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  status: Status.new(
    href: 'href0',
    method: 'method8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

