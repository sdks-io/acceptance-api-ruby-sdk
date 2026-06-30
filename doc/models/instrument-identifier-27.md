
# Instrument Identifier 27

*This model accepts additional fields of type Object.*

## Structure

`InstrumentIdentifier27`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | Unique identifier for the Instrument Identifier token that was created as part of a bundled TOKEN_CREATE action.<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `32` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
instrument_identifier27 = InstrumentIdentifier27.new(
  id: 'id2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

