
# Bill to 14

*This model accepts additional fields of type Object.*

## Structure

`BillTo14`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `email` | `String` | Optional | Email address of the PayPal account holder.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `254` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bill_to14 = BillTo14.new(
  email: 'email8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

