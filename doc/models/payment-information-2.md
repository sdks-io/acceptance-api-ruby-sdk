
# Payment Information 2

*This model accepts additional fields of type Object.*

## Structure

`PaymentInformation2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_features` | [`AccountFeatures1`](../../doc/models/account-features-1.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_information2 = PaymentInformation2.new(
  account_features: AccountFeatures1.new(
    category: 'category6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

