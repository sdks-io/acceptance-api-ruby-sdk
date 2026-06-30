
# Bank Account 1

*This model accepts additional fields of type Object.*

## Structure

`BankAccount1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `number` | `String` | Optional | Account number.<br><br>When processing encoded account numbers, use this field for the encoded account number.<br><br>**Constraints**: *Maximum Length*: `17` |
| `routing_number` | `String` | Optional | Bank routing number. This is also called the transit number.<br><br># For details, see `ecp_rdfi` field description in the [Electronic Check Services Using the SCMP API Guide.]( |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bank_account1 = BankAccount1.new(
  number: 'number8',
  routing_number: 'routingNumber6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

