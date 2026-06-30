
# Issuer 1

*This model accepts additional fields of type Object.*

## Structure

`Issuer1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional, Read-only | issuer name. |
| `short_description` | `String` | Optional, Read-only | issuer short description. |
| `long_description` | `String` | Optional, Read-only | issuer long  description. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
issuer1 = Issuer1.new(
  name: 'name8',
  short_description: 'shortDescription6',
  long_description: 'longDescription8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

