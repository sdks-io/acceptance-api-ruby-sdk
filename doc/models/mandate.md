
# Mandate

*This model accepts additional fields of type Object.*

## Structure

`Mandate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `clearing_date` | `String` | Optional | This is the date on which the SEPA DD should be executed. Debit date: the day on which the payer's account is debited.<br><br>**Constraints**: *Maximum Length*: `8` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
mandate = Mandate.new(
  clearing_date: 'clearingDate6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

