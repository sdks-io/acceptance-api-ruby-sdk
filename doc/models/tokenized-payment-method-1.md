
# Tokenized Payment Method 1

*This model accepts additional fields of type Object.*

## Structure

`TokenizedPaymentMethod1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | The PayPal-generated ID for the token.<br><br>**Constraints**: *Maximum Length*: `255` |
| `status` | `String` | Optional | The vault status.<br>Possible Values:<br><br>- `VAULTED`<br>- `CREATED`<br>- `APPROVED`<br><br>**Constraints**: *Maximum Length*: `255` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
tokenized_payment_method1 = TokenizedPaymentMethod1.new(
  id: 'id4',
  status: 'status4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

