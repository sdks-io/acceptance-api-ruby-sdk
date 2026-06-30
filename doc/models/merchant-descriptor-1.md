
# Merchant Descriptor 1

*This model accepts additional fields of type Object.*

## Structure

`MerchantDescriptor1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `store_id` | `String` | Optional | The identifier of the store.<br><br>**Constraints**: *Maximum Length*: `50` |
| `store_name` | `String` | Optional | The name of the store.<br><br>**Constraints**: *Maximum Length*: `50` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
merchant_descriptor1 = MerchantDescriptor1.new(
  store_id: 'storeId6',
  store_name: 'storeName4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

