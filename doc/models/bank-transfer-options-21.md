
# Bank Transfer Options 21

*This model accepts additional fields of type Object.*

## Structure

`BankTransferOptions21`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sec_code` | `String` | Optional | Specifies the authorization method for the transaction.<br><br>Possible values:<br><br>- `ARC`: account receivable conversion<br>- `CCD`: corporate cash disbursement<br>- `POP`: point of purchase conversion<br>- `PPD`: prearranged payment and deposit entry<br>- `TEL`: telephone-initiated entry<br>- `WEB`: internet-initiated entry |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bank_transfer_options21 = BankTransferOptions21.new(
  sec_code: 'secCode4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

