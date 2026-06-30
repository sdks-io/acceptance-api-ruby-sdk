
# Buyer Information 8

*This model accepts additional fields of type Object.*

## Structure

`BuyerInformation8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `personal_identification` | [`Array[PersonalIdentification6]`](../../doc/models/personal-identification-6.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
buyer_information8 = BuyerInformation8.new(
  personal_identification: [
    PersonalIdentification6.new(
      type: 'type2',
      id: 'id8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    PersonalIdentification6.new(
      type: 'type2',
      id: 'id8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    PersonalIdentification6.new(
      type: 'type2',
      id: 'id8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

