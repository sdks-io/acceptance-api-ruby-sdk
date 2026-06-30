
# Passive Profile

*This model accepts additional fields of type Object.*

## Structure

`PassiveProfile`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | The name of the profile. |
| `decision` | `String` | Optional | Decision returned by the profile; this field contains one of these values:<br><br>- ACCEPT<br>- REJECT<br>- REVIEW |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
passive_profile = PassiveProfile.new(
  name: 'name8',
  decision: 'decision4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

