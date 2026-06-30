
# Bank Transfer Options 4

*This model accepts additional fields of type Object.*

## Structure

`BankTransferOptions4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sec_code` | `String` | Optional | Specifies the authorization method for the transaction.<br><br>#### TeleCheck<br><br>Possible Values:<br><br>- `ARC`: account receivable conversion<br>- `CCD`: corporate cash disbursement<br>- `POP`: point of purchase conversion<br>- `PPD`: prearranged payment and deposit entry<br>- `TEL`: telephone-initiated entry<br>- `WEB`: internet-initiated entry<br><br># For details, see `ecp_sec_code` field description in the [Electronic Check Services Using the SCMP API Guide.](<br><br>**Constraints**: *Maximum Length*: `3` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bank_transfer_options4 = BankTransferOptions4.new(
  sec_code: 'SECCode8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

