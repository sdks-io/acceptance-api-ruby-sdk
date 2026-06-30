
# Authorization Options 1

*This model accepts additional fields of type Object.*

## Structure

`AuthorizationOptions1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pan_return_indicator` | `String` | Optional | #### Visa Platform Connect<br><br>The field contains the PAN translation indicator for American Express Contactless Transaction. Valid value is<br><br>1- Expresspay Translation, PAN request<br>2- Expresspay Translation, PAN and Expiry date request<br><br>**Constraints**: *Maximum Length*: `1` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
authorization_options1 = AuthorizationOptions1.new(
  pan_return_indicator: 'panReturnIndicator8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

