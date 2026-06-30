
# Promotion Information

*This model accepts additional fields of type Object.*

## Structure

`PromotionInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `additional_code` | `String` | Optional | Additional rental agency marketed coupons for consumers to discount the rate of the vehicle rental agreement.<br><br>**Constraints**: *Maximum Length*: `12` |
| `code` | `String` | Optional | Code for a promotion or discount.<br><br>**Constraints**: *Maximum Length*: `12` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
promotion_information = PromotionInformation.new(
  additional_code: 'additionalCode8',
  code: 'code2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

