
# Merchant Descriptor 13

*This model accepts additional fields of type Object.*

## Structure

`MerchantDescriptor13`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `alternate_name` | `String` | Optional | Alternate contact information for your business,such as an email address or URL.<br>This value might be displayed on the cardholder’s statement.<br>When you do not include this value in your capture or credit request, the merchant URL from your Visa Acceptance account is used.<br>Important This value must consist of English characters<br><br>**Constraints**: *Maximum Length*: `13` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
merchant_descriptor13 = MerchantDescriptor13.new(
  alternate_name: 'alternateName6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

