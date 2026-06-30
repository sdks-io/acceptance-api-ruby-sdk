
# User Agent 2

*This model accepts additional fields of type Object.*

## Structure

`UserAgent2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `url` | `String` | Optional | Url for the image<br><br>**Constraints**: *Maximum Length*: `255` |
| `width` | `Integer` | Optional | Width of the image |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
user_agent2 = UserAgent2.new(
  url: 'url2',
  width: 250,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

