
# Raw Datum

*This model accepts additional fields of type Object.*

## Structure

`RawDatum`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | `String` | Optional | Field that contains the device fingerprint data from the specified provider. The value should be Base64 encoded. |
| `provider` | `String` | Optional | Possible values:<br><br>- cardinal<br>- inauth<br>- threatmetrix<br><br>**Constraints**: *Maximum Length*: `32` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
raw_datum = RawDatum.new(
  data: 'data4',
  provider: 'provider6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

