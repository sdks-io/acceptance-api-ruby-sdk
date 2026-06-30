
# Payment Instrument 1

*This model accepts additional fields of type Object.*

## Structure

`PaymentInstrument1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `default` | `TrueClass \| FalseClass` | Optional | Flag that specifies if the Payment Instrument should be made the Customers default.<br>Possible values:<br><br>- true<br>- false : (default)<br><br>**Default**: `false` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_instrument1 = PaymentInstrument1.new(
  default: false,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

