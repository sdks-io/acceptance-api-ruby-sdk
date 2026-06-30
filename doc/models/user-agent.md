
# User Agent

The images to be used as background on Klarna’s payment page (the
image best matching the resolution will be used). This is a pass-through
field. Check Klarna’s documentation for more information about the correct
format. This value can also be set in the merchant configuration.

*This model accepts additional fields of type Object.*

## Structure

`UserAgent`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `url` | `String` | Optional | Url for the image<br><br>**Constraints**: *Maximum Length*: `255` |
| `width` | `Integer` | Optional | Width of the image |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
user_agent = UserAgent.new(
  url: 'url6',
  width: 218,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

