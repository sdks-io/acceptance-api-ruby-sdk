
# Processing Information 17

*This model accepts additional fields of type Object.*

## Structure

`ProcessingInformation17`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_id` | `String` | Optional | This field is to accept the id of credit/capture in the body of the requests so the type of void can be identified and processed correctly.<br><br>**Constraints**: *Maximum Length*: `28` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
processing_information17 = ProcessingInformation17.new(
  payment_id: 'paymentId4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

