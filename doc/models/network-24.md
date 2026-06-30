
# Network 24

*This model accepts additional fields of type Object.*

## Structure

`Network24`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | This field contains a code that identifies the network.<br>Please refer [Network ID and Sharing Group Code](<br><br>**Constraints**: *Maximum Length*: `5` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
network24 = Network24.new(
  id: 'id8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

