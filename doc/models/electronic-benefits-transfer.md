
# Electronic Benefits Transfer

*This model accepts additional fields of type Object.*

## Structure

`ElectronicBenefitsTransfer`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `category` | `String` | Optional | Flag that specifies the category for the EBT transaction.<br><br>Possible values:<br><br>- `CASH`: Cash benefits, which can be used to purchase any item at a participating retailer, as well as to obtain cash-back or make a cash withdrawal from a participating ATM.<br>- `FOOD`: Food stamp benefits, which can be used only to purchase food items authorized by the USDA SNAP program.<br><br>#### PIN debit<br><br>Required field for EBT transactions that use PIN debit credit or PIN debit purchase; otherwise, not used.<br><br>**Constraints**: *Maximum Length*: `4` |
| `voucher_serial_number` | `String` | Optional | The serial number printed on the EBT voucher.<br><br>#### PIN debit<br><br>Required field for EBT voucher transactions that use PIN debit purchase; otherwise, not used.<br><br>**Constraints**: *Maximum Length*: `15` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
electronic_benefits_transfer = ElectronicBenefitsTransfer.new(
  category: 'category4',
  voucher_serial_number: 'voucherSerialNumber4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

