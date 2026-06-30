
# Options

*This model accepts additional fields of type Object.*

## Structure

`Options`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | Payment option ID name.<br>This is the bank’s swift code.Include the option ID name returned in the Options service response.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `60` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
options = Options.new(
  id: 'id2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

