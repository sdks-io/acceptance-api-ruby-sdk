
# Purchase Options 2

*This model accepts additional fields of type Object.*

## Structure

`PurchaseOptions2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `is_electronic_benefits_transfer` | `TrueClass \| FalseClass` | Optional | Flag that indicates whether this transaction is an EBT transaction. Possible values:<br><br>- `true`<br>- `false`<br><br>#### PIN debit<br><br>Required field for EBT and EBT voucher transactions that use PIN debit credit or PIN debit purchase; otherwise, not used. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
purchase_options2 = PurchaseOptions2.new(
  is_electronic_benefits_transfer: false,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

