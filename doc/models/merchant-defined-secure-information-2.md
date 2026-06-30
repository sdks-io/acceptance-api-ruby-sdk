
# Merchant Defined Secure Information 2

*This model accepts additional fields of type Object.*

## Structure

`MerchantDefinedSecureInformation2`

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
merchant_defined_secure_information2 = MerchantDefinedSecureInformation2.new(
  secure1: 'secure10',
  secure2: 'secure24',
  secure3: 'secure38',
  secure4: 'secure42',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

