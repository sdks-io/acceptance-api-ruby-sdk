
# Instrument Identifier 2

*This model accepts additional fields of type Object.*

## Structure

`InstrumentIdentifier2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | Unique identifier for the Instrument Identifier token used in the transaction.<br>When you include this value in your request, many of the fields that can be supplied for an authorization or credit<br>become optional.<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `32` |
| `state` | `String` | Optional | Issuers state for the card number.<br>Valid values:<br><br>- ACTIVE<br>- CLOSED : The account has been closed. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
instrument_identifier2 = InstrumentIdentifier2.new(
  id: 'id8',
  state: 'state4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

