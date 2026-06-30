
# Payout Options

*This model accepts additional fields of type Object.*

## Structure

`PayoutOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payout_inquiry` | `String` | Optional | If true then provide attributes related to fund transfer/payouts. If payout information not found then response will have standard account lookup.<br>Possible values:<br><br>- `true`<br>- `false`<br><br>**Constraints**: *Maximum Length*: `5` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payout_options = PayoutOptions.new(
  payout_inquiry: 'payoutInquiry2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

