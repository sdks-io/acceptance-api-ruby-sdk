
# Oct Surcharge

*This model accepts additional fields of type Object.*

## Structure

`OctSurcharge`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `String` | Optional | The surcharge amount is included in the total transaction amount but is passed in a separate field to the issuer and acquirer for tracking.<br>The issuer can provide information about the surcharge amount to the customer.<br><br>If the amount is positive, then it is a debit for the customer.<br><br>If the amount is negative, then it is a credit for the customer.<br><br>**Constraints**: *Maximum Length*: `8` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
oct_surcharge = OctSurcharge.new(
  amount: 'amount2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

