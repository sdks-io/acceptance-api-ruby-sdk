
# Recurring Options

*This model accepts additional fields of type Object.*

## Structure

`RecurringOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `loan_payment` | `TrueClass \| FalseClass` | Optional | Flag that indicates whether this is a payment towards an existing contractual loan.<br><br>Possible values:<br><br>- `true`: Loan payment<br>- `false`: (default) Not a loan payment<br><br>**Default**: `false` |
| `first_recurring_payment` | `TrueClass \| FalseClass` | Optional | Flag that indicates whether this transaction is the first in a series of recurring payments.<br><br>This field is supported only for **Atos**, **FDC Nashville Global**, and **OmniPay Direct**.<br><br>Possible values:<br><br>- `true` Indicates this is the first payment in a series of recurring payments<br>- `false` (default) Indicates this is not the first payment in a series of recurring payments.<br><br>**Default**: `false` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
recurring_options = RecurringOptions.new(
  loan_payment: false,
  first_recurring_payment: false,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

