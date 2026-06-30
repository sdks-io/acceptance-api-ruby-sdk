
# Processing Information 2

*This model accepts additional fields of type Object.*

## Structure

`ProcessingInformation2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization_options` | [`AuthorizationOptions3`](../../doc/models/authorization-options-3.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
processing_information2 = ProcessingInformation2.new(
  authorization_options: AuthorizationOptions3.new(
    initiator: Initiator1.new(
      stored_credential_used: false,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

