
# Account 9

*This model accepts additional fields of type Object.*

## Structure

`Account9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `number` | `String` | Optional | Customer’s bank account number.<br><br>#### BACS<br><br>Required for Create Mandate, Import Mandate, and Update Mandate<br><br>**Constraints**: *Maximum Length*: `30` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
account9 = Account9.new(
  number: 'number0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

