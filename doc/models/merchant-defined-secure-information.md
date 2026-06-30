
# Merchant Defined Secure Information

The object containing the secure data that the merchant defines.

*This model accepts additional fields of type Object.*

## Structure

`MerchantDefinedSecureInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `secure_1` | `String` | Optional | The value you assign for your merchant-secure data field 1.<br><br>**Constraints**: *Maximum Length*: `2048` |
| `secure_2` | `String` | Optional | The value you assign for your merchant-secure data field 2.<br><br>**Constraints**: *Maximum Length*: `2048` |
| `secure_3` | `String` | Optional | The value you assign for your merchant-secure data field 3.<br><br>**Constraints**: *Maximum Length*: `2048` |
| `secure_4` | `String` | Optional | The value you assign for your merchant-secure data field 4.<br><br>**Constraints**: *Maximum Length*: `2048` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
merchant_defined_secure_information = MerchantDefinedSecureInformation.new(
  secure1: 'secure12',
  secure2: 'secure26',
  secure3: 'secure30',
  secure4: 'secure44',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

