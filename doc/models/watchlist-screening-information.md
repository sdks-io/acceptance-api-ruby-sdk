
# Watchlist Screening Information

*This model accepts additional fields of type Object.*

## Structure

`WatchlistScreeningInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `address_operator` | `String` | Optional | Parts of the customer’s information that must match with an entry in the DPL (denied parties list)<br>before a match occurs. This field can contain one of the following values:<br><br>- AND: (default) The customer’s name or company and the customer’s address must appear in the database.<br>- OR: The customer’s name must appear in the database.<br>- IGNORE: You want the service to detect a match only of the customer’s name or company but not of the address. |
| `weights` | [`Weights`](../../doc/models/weights.md) | Optional | - |
| `sanction_lists` | `Array[String]` | Optional | Use this field to specify which list(s) you want checked with the request.<br>The reply will include the list name as well as the response data.<br>To check against multiple lists, enter multiple list codes separated by a caret (^).<br>For more information, see "Restricted and Denied Parties List," page 68.<br><br>**Constraints**: *Maximum Length*: `255` |
| `proceed_on_match` | `TrueClass \| FalseClass` | Optional | Indicates whether the transaction should proceed if there is a match.<br>Possible values:<br><br>- `true`: Transaction proceeds even when match is found in the Denied Parties List. The match is noted in the response.<br>- `false`: Normal watchlist screening behavior occurs. (Transaction stops if a match to DPL occurs. Transaction proceeds if no match.) |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
watchlist_screening_information = WatchlistScreeningInformation.new(
  address_operator: 'addressOperator2',
  weights: Weights.new(
    address: 'address2',
    company: 'company4',
    name: 'name6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  sanction_lists: [
    'sanctionLists3'
  ],
  proceed_on_match: false,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

