
# Instrument Identifier

*This model accepts additional fields of type Object.*

## Structure

`InstrumentIdentifier`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | Unique identifier for the Instrument Identifier token used in the transaction.<br>When you include this value in your request, many of the fields that can be supplied for an authorization or credit<br>become optional.<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `32` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
instrument_identifier = InstrumentIdentifier.new(
  id: 'id6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

