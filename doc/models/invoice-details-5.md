
# Invoice Details 5

*This model accepts additional fields of type Object.*

## Structure

`InvoiceDetails5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `level_3_transmission_status` | `TrueClass \| FalseClass` | Optional | Indicates whether Visa Acceptance sent the Level III information to the processor. The possible values are:<br><br>If your account is not enabled for Level III data or if you did not include the purchasing level field in your<br>request, Visa Acceptance does not include the Level III data in the request sent to the processor.<br><br>Possible values:<br><br>- **true**<br>- **false** |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
invoice_details5 = InvoiceDetails5.new(
  level3_transmission_status: false,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

