
# Morphing

*This model accepts additional fields of type Object.*

## Structure

`Morphing`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `count` | `Integer` | Optional | Morphing count specified by the number #.<br><br>**Note** The count is not returned for the initial transaction. |
| `field_name` | `String` | Optional | Field name of the morphing element. specified by the setting that you chose in the<br>Velocity Editor.<br><br>For all possible values, see the `decisionReply_morphingElement_#_fieldName` field description in the _Decision Manager Using the SCMP API Developer Guide_ on the [Visa Acceptance Business Center.]( Click **Decision Manager** > **Documentation** > **Guides** > _Decision Manager Using the SCMP API Developer Guide_ (PDF link).<br><br>**Constraints**: *Maximum Length*: `255` |
| `information_code` | `String` | Optional | Identifier that Visa Acceptance assigned to the velocity rule specified by the number #.<br><br>For all possible values, see the `decision_velocity_morphing_#_info_code` field description in the _Decision Manager Using the SCMP API Developer Guide_ on the [Visa Acceptance Business Center.]( Click **Decision Manager** ><br><br>**Constraints**: *Maximum Length*: `255` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
morphing = Morphing.new(
  count: 234,
  field_name: 'fieldName4',
  information_code: 'informationCode8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

