
# Shipping Details 5

*This model accepts additional fields of type Object.*

## Structure

`ShippingDetails5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `shipping_method` | `String` | Optional | Shipping method for the product. Possible values:<br><br>- `lowcost`: Lowest-cost service<br>- `sameday`: Courier or same-day service<br>- `oneday`: Next-day or overnight service<br>- `twoday`: Two-day service<br>- `threeday`: Three-day service<br>- `pickup`: Store pick-up<br>- `other`: Other shipping method<br>- `none`: No shipping method because product is a service or subscription<br><br>**Constraints**: *Maximum Length*: `32` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
shipping_details5 = ShippingDetails5.new(
  shipping_method: 'shippingMethod8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

