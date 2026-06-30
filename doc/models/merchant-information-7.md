
# Merchant Information 7

*This model accepts additional fields of type Object.*

## Structure

`MerchantInformation7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transaction_local_date_time` | `String` | Optional | Local Time of the transaction<br>Set the timestamp for the exchange rate by ISO 8601 UTC format.<br>Format: “YYYYMMdd’T’HHmmss’Z’”  (20151103T123456Z)<br><br>**Constraints**: *Maximum Length*: `16` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
merchant_information7 = MerchantInformation7.new(
  transaction_local_date_time: 'transactionLocalDateTime6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

