
# Profile 1

*This model accepts additional fields of type Object.*

## Structure

`Profile1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | Name of the active profile chosen by the profile selector. If no profile selector exists,<br>the default active profile is chosen.<br><br>**Note** By default, your default profile is the active profile, or the Profile Selector chooses the active profile. Use this field<br>only if you want to specify the name of a different profile. The passed-in profile will then become the active profile.<br><br>**Constraints**: *Maximum Length*: `30` |
| `desination_queue` | `String` | Optional | Name of the queue where orders that are not automatically accepted are sent.<br><br>**Constraints**: *Maximum Length*: `255` |
| `selector_rule` | `String` | Optional | Name of the profile selector rule that chooses the profile to use for the<br>transaction. If no profile selector exists, the value is Default Active Profile.<br><br>**Constraints**: *Maximum Length*: `255` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
profile1 = Profile1.new(
  name: 'name2',
  desination_queue: 'desinationQueue8',
  selector_rule: 'selectorRule0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

