
# Instrument Identifier 10

*This model accepts additional fields of type Object.*

## Structure

`InstrumentIdentifier10`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | The Id of the Instrument Identifier linked to the Payment Instrument.<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `32` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
instrument_identifier10 = InstrumentIdentifier10.new(
  id: 'id4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

