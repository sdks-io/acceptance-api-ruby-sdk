
# Tokenized Payment Method 4

*This model accepts additional fields of type Object.*

## Structure

`TokenizedPaymentMethod4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | The PayPal-generated ID for the token.<br><br>**Constraints**: *Maximum Length*: `255` |
| `usage_type` | `String` | Optional | Indicates the type of vaulting relationship. Valid values:<br><br>- “MERCHANT”: Single merchant relationship.<br>- “PLATFORM”: Platform hosting multiple merchants.<br><br>**Constraints**: *Maximum Length*: `255` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
tokenized_payment_method4 = TokenizedPaymentMethod4.new(
  id: 'id4',
  usage_type: 'usageType4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

