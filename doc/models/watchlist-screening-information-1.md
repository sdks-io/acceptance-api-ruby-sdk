
# Watchlist Screening Information 1

*This model accepts additional fields of type Object.*

## Structure

`WatchlistScreeningInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ip_country_confidence` | `Integer` | Optional | Likelihood that the country associated with the customer’s IP address was identified correctly.<br>Returns a value from 1–100, where 100 indicates the highest likelihood.<br>If the country cannot be determined, the value is –1.<br><br>**Constraints**: `>= -1`, `<= 100` |
| `info_codes` | `Array[String]` | Optional | Returned when the Denied Parties List check (first two codes) or the export service (all others) would have<br>declined the transaction. This field can contain one or more of these values:<br><br>- `MATCH-DPC`: Denied Parties List match.<br>- `UNV-DPC`: Denied Parties List unavailable.<br>- `MATCH-BCO`: Billing country restricted.<br>- `MATCH-EMCO`: Email country restricted.<br>- `MATCH-HCO`: Host name country restricted.<br>- `MATCH-IPCO`: IP country restricted.<br>- `MATCH-SCO`: Shipping country restricted.<br><br>**Constraints**: *Maximum Length*: `255` |
| `watch_list` | [`WatchList`](../../doc/models/watch-list.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
watchlist_screening_information1 = WatchlistScreeningInformation1.new(
  ip_country_confidence: 100,
  info_codes: [
    'infoCodes2'
  ],
  watch_list: WatchList.new(
    matches: [
      Match.new(
        addresses: [
          'addresses8'
        ],
        sanction_list: 'sanctionList4',
        aliases: [
          'aliases0',
          'aliases1',
          'aliases2'
        ],
        programs: [
          'programs3',
          'programs4'
        ],
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      Match.new(
        addresses: [
          'addresses8'
        ],
        sanction_list: 'sanctionList4',
        aliases: [
          'aliases0',
          'aliases1',
          'aliases2'
        ],
        programs: [
          'programs3',
          'programs4'
        ],
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      Match.new(
        addresses: [
          'addresses8'
        ],
        sanction_list: 'sanctionList4',
        aliases: [
          'aliases0',
          'aliases1',
          'aliases2'
        ],
        programs: [
          'programs3',
          'programs4'
        ],
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      )
    ],
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

