
# Request

*This model accepts additional fields of type Object.*

## Structure

`Request`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `processing_information` | [`ProcessingInformation27`](../../doc/models/processing-information-27.md) | Optional | - |
| `payment_information` | [`PaymentInformation29`](../../doc/models/payment-information-29.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
request = Request.new(
  processing_information: ProcessingInformation27.new(
    action_list: [
      'actionList3',
      'actionList4'
    ],
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  payment_information: PaymentInformation29.new(
    payment_type: PaymentType11.new(
      name: 'name6',
      method: Method2.new(
        name: 'name6',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    tokenized_payment_method: TokenizedPaymentMethod.new(
      id: 'id0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

