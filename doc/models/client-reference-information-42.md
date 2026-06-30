
# Client Reference Information 42

*This model accepts additional fields of type Object.*

## Structure

`ClientReferenceInformation42`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `String` | Optional | Client-generated order reference or tracking number.<br><br>**Constraints**: *Maximum Length*: `50` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
client_reference_information42 = ClientReferenceInformation42.new(
  code: 'code2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

