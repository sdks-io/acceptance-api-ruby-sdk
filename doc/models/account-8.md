
# Account 8

*This model accepts additional fields of type Object.*

## Structure

`Account8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `iban_suffix` | `String` | Optional | The description for this field is not available. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
account8 = Account8.new(
  iban_suffix: 'ibanSuffix0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

