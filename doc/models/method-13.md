
# Method 13

*This model accepts additional fields of type Object.*

## Structure

`Method13`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | Identifier for the payment type.<br>Possible Values:<br><br>- SENTENIAL<br>- PAYPAL<br><br>#### SEPA/BACS<br><br>Required for mandates services<br><br>#### Paypal<br><br>Required for billing agreements |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
method13 = Method13.new(
  name: 'name0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

