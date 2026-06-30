
# Object Information

*This model accepts additional fields of type Object.*

## Structure

`ObjectInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `title` | `String` | Optional | Name or title of the customer.<br><br>**Constraints**: *Maximum Length*: `60` |
| `comment` | `String` | Optional | Comments that you can make about the customer.<br><br>**Constraints**: *Maximum Length*: `150` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
object_information = ObjectInformation.new(
  title: 'title8',
  comment: 'comment6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

