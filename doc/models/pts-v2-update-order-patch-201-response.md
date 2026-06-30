
# Pts V2 Update Order Patch 201 Response

*This model accepts additional fields of type Object.*

## Structure

`PtsV2UpdateOrderPatch201Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | `String` | Optional | The status of the submitted transaction.<br>Possible values:<br><br>- CREATED<br>- SAVED<br>- APPROVED<br>- VOIDED<br>- COMPLETED<br>- PAYER_ACTION_REQUIRED |
| `processor_information` | [`ProcessorInformation22`](../../doc/models/processor-information-22.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
pts_v2_update_order_patch201_response = PtsV2UpdateOrderPatch201Response.new(
  status: 'COMPLETED',
  processor_information: ProcessorInformation22.new(
    transaction_id: '1234qwerty1234',
    network_transaction_id: '123qwerty123',
    payment_url: 'paymentUrl0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

