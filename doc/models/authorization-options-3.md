
# Authorization Options 3

*This model accepts additional fields of type Object.*

## Structure

`AuthorizationOptions3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `initiator` | [`Initiator1`](../../doc/models/initiator-1.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
authorization_options3 = AuthorizationOptions3.new(
  initiator: Initiator1.new(
    stored_credential_used: false,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

