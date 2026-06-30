
# Bank Transfer Options 1

*This model accepts additional fields of type Object.*

## Structure

`BankTransferOptions1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `settlement_method` | `String` | Optional | Method used for settlement.<br><br>Possible values:<br><br>- `A`: Automated Clearing House (default for credits and for transactions using Canadian dollars)<br>- `F`: Facsimile draft (U.S. dollars only)<br>- `B`: Best possible (U.S. dollars only) (default if the field has not already been configured for your<br>  merchant ID)<br><br>**Constraints**: *Maximum Length*: `1` |
| `fraud_screening_level` | `String` | Optional | Level of fraud screening.<br><br>Possible values:<br><br>- `1`: Validation — default if the field has not already been configured for your merchant ID<br>- `2`: Verification<br><br>**Constraints**: *Maximum Length*: `1` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bank_transfer_options1 = BankTransferOptions1.new(
  settlement_method: 'settlementMethod8',
  fraud_screening_level: 'fraudScreeningLevel2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

