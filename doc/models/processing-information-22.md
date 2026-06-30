
# Processing Information 22

*This model accepts additional fields of type Object.*

## Structure

`ProcessingInformation22`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `intents_id` | `String` | Optional | Set to the value of the requestID field returned in the order service response.<br><br>**Constraints**: *Maximum Length*: `26` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
processing_information22 = ProcessingInformation22.new(
  intents_id: 'intentsId6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

