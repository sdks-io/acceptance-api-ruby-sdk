
# Payment Account Information

*This model accepts additional fields of type Object.*

## Structure

`PaymentAccountInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `card` | [`Card1`](../../doc/models/card-1.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_account_information = PaymentAccountInformation.new(
  card: Card1.new(
    suffix: 'suffix4',
    expiration_month: 'expirationMonth4',
    expiration_year: 'expirationYear0',
    type: 'type4',
    prefix: 'prefix4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

