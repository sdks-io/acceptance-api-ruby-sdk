
# Unscheduled Payment Information

*This model accepts additional fields of type Object.*

## Structure

`UnscheduledPaymentInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `String` | Optional | Indicates the type of unscheduled payment. This field is required for unscheduled payments CIT/MIT Possible values:<br>1: First unscheduled transaction.<br>2: Subsequent unscheduled transaction.<br><br>**Constraints**: *Maximum Length*: `1` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
unscheduled_payment_information = UnscheduledPaymentInformation.new(
  type: 'type6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

