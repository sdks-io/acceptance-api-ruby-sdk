
# Client Reference Information 29

*This model accepts additional fields of type Object.*

## Structure

`ClientReferenceInformation29`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `String` | Optional | Merchant-generated order reference or tracking number. It is recommended that you send a unique value for each transaction so that you can perform meaningful searches for the transaction.<br><br>**Constraints**: *Maximum Length*: `50` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
client_reference_information29 = ClientReferenceInformation29.new(
  code: 'code4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

