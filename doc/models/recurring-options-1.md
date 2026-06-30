
# Recurring Options 1

*This model accepts additional fields of type Object.*

## Structure

`RecurringOptions1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `loan_payment` | `TrueClass \| FalseClass` | Optional | Flag that indicates whether this is a payment towards an existing contractual loan.<br><br>Possible values:<br><br>- `true`: Loan payment<br>- `false`: (default) Not a loan payment<br><br>**Default**: `false` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
recurring_options1 = RecurringOptions1.new(
  loan_payment: false,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

