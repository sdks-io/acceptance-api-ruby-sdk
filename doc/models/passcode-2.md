
# Passcode 2

*This model accepts additional fields of type Object.*

## Structure

`Passcode2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `value` | `String` | Optional | OTP generated at issuer. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
passcode2 = Passcode2.new(
  value: 'value0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

