
# Profile

Identifies a risk profile.

*This model accepts additional fields of type Object.*

## Structure

`Profile`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | Name of the active profile chosen by the profile selector. If no profile selector exists,<br>the default active profile is chosen.<br><br>**Note** By default, your default profile is the active profile, or the Profile Selector chooses the active profile. Use this field<br>only if you want to specify the name of a different profile. The passed-in profile will then become the active profile.<br><br>**Constraints**: *Maximum Length*: `30` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
profile = Profile.new(
  name: 'name0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

