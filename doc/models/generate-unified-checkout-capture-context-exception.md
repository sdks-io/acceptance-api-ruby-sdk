
# Generate Unified Checkout Capture Context Exception

*This model accepts additional fields of type Object.*

## Structure

`GenerateUnifiedCheckoutCaptureContextException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `correlation_id` | `String` | Optional | - |
| `details` | [`Array[Detail66]`](../../doc/models/detail-66.md) | Optional | - |
| `information_link` | `String` | Optional | - |
| `message` | `String` | Required | - |
| `reason` | [`Reason`](../../doc/models/reason.md) | Required | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
generate_unified_checkout_capture_context_exception = GenerateUnifiedCheckoutCaptureContextException.new(
  message: 'message0',
  reason: Reason::CREATE_TOKEN_XHR_ERROR,
  correlation_id: 'correlationId0',
  details: [
    Detail66.new(
      location: 'location4',
      message: 'message0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  information_link: 'informationLink8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

