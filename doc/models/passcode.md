
# Passcode

Passcode by issuer for ID&V.

*This model accepts additional fields of type Object.*

## Structure

`Passcode`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `value` | `String` | Optional | OTP generated at issuer. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
passcode = Passcode.new(
  value: 'value6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

