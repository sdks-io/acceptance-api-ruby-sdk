
# Consumer Authentication Response

*This model accepts additional fields of type Object.*

## Structure

`ConsumerAuthenticationResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `String` | Optional | Mapped response code for Visa Secure and American Express SafeKey.<br><br>**Constraints**: *Maximum Length*: `3` |
| `code_raw` | `String` | Optional | Raw response code sent directly from the processor for Visa Secure and American Express SafeKey:<br><br>**Constraints**: *Maximum Length*: `3` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
consumer_authentication_response = ConsumerAuthenticationResponse.new(
  code: 'code8',
  code_raw: 'codeRaw4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

