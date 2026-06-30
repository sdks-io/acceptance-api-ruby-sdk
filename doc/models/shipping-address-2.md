
# Shipping Address 2

*This model accepts additional fields of type Object.*

## Structure

`ShippingAddress2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `href` | `String` | Optional | This is the endpoint of the resource that was created by the successful request. |
| `method` | `String` | Optional | `method` refers to the HTTP method that you can send to the `self` endpoint to retrieve details of the resource. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
shipping_address2 = ShippingAddress2.new(
  href: 'href8',
  method: 'method0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

