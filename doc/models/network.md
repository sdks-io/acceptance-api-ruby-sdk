
# Network

*This model accepts additional fields of type Object.*

## Structure

`Network`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | This field contains a code that identifies the network.<br>[List of Network ID and Sharing Group Code]( |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
network = Network.new(
  id: 'id4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

