
# Merchant Information 1

*This model accepts additional fields of type Object.*

## Structure

`MerchantInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchant_name` | `String` | Optional | Use this field only if you are requesting payment with Payer Authentication serice together.<br><br>Your company’s name as you want it to appear to the customer in the issuing bank’s authentication form.<br>This value overrides the value specified by your merchant bank.<br><br>**Constraints**: *Maximum Length*: `25` |
| `merchant_descriptor` | [`MerchantDescriptor1`](../../doc/models/merchant-descriptor-1.md) | Optional | - |
| `return_url` | `String` | Optional | URL for displaying payment results to the consumer (notifications) after the transaction is processed. Usually this URL belongs to merchant and its behavior is defined by merchant<br><br>**Constraints**: *Minimum Length*: `7`, *Maximum Length*: `255` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
merchant_information1 = MerchantInformation1.new(
  merchant_name: 'merchantName2',
  merchant_descriptor: MerchantDescriptor1.new(
    store_id: 'storeId6',
    store_name: 'storeName4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  return_url: 'returnUrl0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

