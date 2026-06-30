
# Bank Transfer Options 3

*This model accepts additional fields of type Object.*

## Structure

`BankTransferOptions3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `settlement_method` | `String` | Optional | Method used for settlement.<br><br>Possible values:<br><br>- `A`: Automated Clearing House (default for credits and for transactions using Canadian dollars)<br>- `F`: Facsimile draft (U.S. dollars only)<br>- `B`: Best possible (U.S. dollars only) (default if the field has not already been configured for your<br>  merchant ID)<br><br>**Constraints**: *Maximum Length*: `1` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bank_transfer_options3 = BankTransferOptions3.new(
  settlement_method: 'settlementMethod6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

