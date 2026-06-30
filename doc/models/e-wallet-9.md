
# E Wallet 9

*This model accepts additional fields of type Object.*

## Structure

`EWallet9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `funding_source` | `String` | Optional | Payment method for the unit purchase.<br>Possible values:<br>UNRESTRICTED (default)—this value is<br>available only when configured by PayPal<br>for the merchant.<br>INSTANT.<br><br>**Constraints**: *Maximum Length*: `30` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
e_wallet9 = EWallet9.new(
  funding_source: 'fundingSource0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

