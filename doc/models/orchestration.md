
# Orchestration

*This model accepts additional fields of type Object.*

## Structure

`Orchestration`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `info_codes` | `Array[String]` | Optional | Infocodes indicating which rules were triggered by the Service Orchestration product.<br><br>**Constraints**: *Maximum Length*: `60` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
orchestration = Orchestration.new(
  info_codes: [
    'infoCodes0'
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

