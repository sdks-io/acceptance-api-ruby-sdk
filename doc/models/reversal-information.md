
# Reversal Information

*This model accepts additional fields of type Object.*

## Structure

`ReversalInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount_details` | [`AmountDetails5`](../../doc/models/amount-details-5.md) | Optional | - |
| `reason` | `String` | Optional | Reason for the authorization reversal. Possible value:<br><br>- `34`: Suspected fraud<br><br>This field is ignored for processors that do not support this value.<br><br>Returned by authorization reversal. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
reversal_information = ReversalInformation.new(
  amount_details: AmountDetails5.new(
    total_amount: 'totalAmount4',
    currency: 'currency0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  reason: 'reason4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

