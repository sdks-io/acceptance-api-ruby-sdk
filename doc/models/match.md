
# Match

*This model accepts additional fields of type Object.*

## Structure

`Match`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `addresses` | `Array[String]` | Optional | Address found on the list specified in export_matchN_list<br>for the entity (name and address) in the request.<br><br>**Constraints**: *Maximum Length*: `255` |
| `sanction_list` | `String` | Optional | List on which the first Denied Parties List check match appears.<br>For a list of codes, see "Denied Parties List Check Codes," page 56.<br><br>**Constraints**: *Maximum Length*: `255` |
| `aliases` | `Array[String]` | Optional | Name found on the list specified in export_matchN_list for the entity (name and address) in the request.<br><br>**Constraints**: *Maximum Length*: `255` |
| `programs` | `Array[String]` | Optional | Sub-lists matched by the order data. List members are separated by carets (^).<br><br>**Constraints**: *Maximum Length*: `255` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
match = Match.new(
  addresses: [
    'addresses6',
    'addresses7',
    'addresses8'
  ],
  sanction_list: 'sanctionList2',
  aliases: [
    'aliases2'
  ],
  programs: [
    'programs1'
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

