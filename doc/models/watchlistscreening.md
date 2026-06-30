
# Watchlistscreening

*This model accepts additional fields of type Object.*

## Structure

`Watchlistscreening`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | `String` | Optional | The status for the call can be:<br><br>- COMPLETED<br>- INVALID_REQUEST<br>- DECLINED |
| `reason` | `String` | Optional | The reason of the status. Value can be<br><br>- `CUSTOMER_WATCHLIST_MATCH`<br>- `ADDRESS_COUNTRY_WATCHLIST_MATCH`<br>- `EMAIL_COUNTRY_WATCHLIST_MATCH`<br>- `IP_COUNTRY_WATCHLIST_MATCH`<br>- `INVALID_MERCHANT_CONFIGURATION` |
| `message` | `String` | Optional | The message describing the reason of the status. Value can be<br><br>- The customer matched the Denied Parties List<br>- The Export bill_country/ship_country  match<br>- Export email_country match<br>- Export hostname_country/ip_country match |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
watchlistscreening = Watchlistscreening.new(
  status: 'status2',
  reason: 'reason4',
  message: 'message0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

