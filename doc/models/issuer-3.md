
# Issuer 3

Issuer associated with the tokenized card.

*This model accepts additional fields of type Object.*

## Structure

`Issuer3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional, Read-only | issuer name. |
| `short_description` | `String` | Optional, Read-only | issuer short description. |
| `long_description` | `String` | Optional, Read-only | issuer long  description. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
issuer3 = Issuer3.new(
  name: 'name6',
  short_description: 'shortDescription8',
  long_description: 'longDescription6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

