
# Shipping Details 8

*This model accepts additional fields of type Object.*

## Structure

`ShippingDetails8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `gift_wrap` | `TrueClass \| FalseClass` | Optional | Boolean that indicates whether the customer requested gift wrapping for this<br>purchase. This field can contain one of the following<br>values:<br><br>- true: The customer requested gift wrapping.<br>- false: The customer did not request gift wrapping. |
| `shipping_method` | `String` | Optional | Shipping method for the product. Possible values:<br><br>- `lowcost`: Lowest-cost service<br>- `sameday`: Courier or same-day service<br>- `oneday`: Next-day or overnight service<br>- `twoday`: Two-day service<br>- `threeday`: Three-day service<br>- `pickup`: Store pick-up<br>- `other`: Other shipping method<br>- `none`: No shipping method because product is a service or subscription<br><br>**Constraints**: *Maximum Length*: `32` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
shipping_details8 = ShippingDetails8.new(
  gift_wrap: false,
  shipping_method: 'shippingMethod8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

