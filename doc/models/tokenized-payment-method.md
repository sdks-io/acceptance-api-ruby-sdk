
# Tokenized Payment Method

*This model accepts additional fields of type Object.*

## Structure

`TokenizedPaymentMethod`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | The PayPal-generated ID for the token.<br><br>**Constraints**: *Maximum Length*: `255` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
tokenized_payment_method = TokenizedPaymentMethod.new(
  id: 'id2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

