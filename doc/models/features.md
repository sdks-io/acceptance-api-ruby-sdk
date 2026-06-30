
# Features

*This model accepts additional fields of type Object.*

## Structure

`Features`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_funding_source` | `String` | Optional | This field contains the account funding source.<br>Possible values:<br><br>- `CREDIT`<br>- `DEBIT`<br>- `PREPAID`<br>- `DEFERRED DEBIT`<br>- `CHARGE`<br><br>**Constraints**: *Maximum Length*: `20` |
| `account_funding_source_sub_type` | `String` | Optional | This field contains the type of prepaid card.<br>Possible values:<br><br>- `Reloadable`<br>- `Non-reloadable`<br><br>**Constraints**: *Maximum Length*: `20` |
| `card_product` | `String` | Optional | This field contains the type of issuer product.<br>Example values:<br><br>- Visa Classic<br>- Visa Signature<br>- Visa Infinite<br><br>**Constraints**: *Maximum Length*: `50` |
| `message_type` | `String` | Optional | This field contains the type of BIN based authentication.<br>Possible values:<br><br>- `S`: Single Message<br>- `D`: Dual Message<br><br>**Constraints**: *Maximum Length*: `1` |
| `acceptance_level` | `String` | Optional | This field contains the acceptance level of the PAN.<br>Possible values:<br><br>- `0` : Normal<br>- `1` : Monitor<br>- `2` : Refuse<br>- `3` : Not Allowed<br>- `4` : Private<br>- `5` : Test<br><br>**Constraints**: *Maximum Length*: `2` |
| `card_platform` | `String` | Optional | This field contains the type of card platform.<br>Possible values:<br><br>- `BUSINESS`<br>- `CONSUMER`<br>- `CORPORATE`<br>- `COMMERCIAL`<br>- `GOVERNMENT`<br><br>**Constraints**: *Maximum Length*: `20` |
| `combo_card` | `String` | Optional | This field indicates the type of combo card.<br>Possible values:<br><br>- 0 (Not a combo card)<br>- 1 (Credit and Prepaid Combo card)<br>- 2 (Credit and Debit Combo card)<br>- 3 (Prepaid Credit and Prepaid Debit combo card)<br><br>**Constraints**: *Maximum Length*: `1` |
| `corporate_purchase` | `TrueClass \| FalseClass` | Optional | This field indicates if the instrument can be used for corporate purchasing. This field is only applicable for American Express cards.<br>Possible values:<br><br>- `true`<br>- `false` |
| `health_card` | `TrueClass \| FalseClass` | Optional | This field indicates if the BIN is for healthcare (HSA/FSA). Currently, this field is only supported for Visa BINs.<br>Possible values:<br><br>- `true`<br>- `false` |
| `shared_bin` | `TrueClass \| FalseClass` | Optional | This field indicates if the BIN is shared by multiple issuers<br>Possible values:<br><br>- `true`<br>- `false` |
| `pos_domestic_only` | `TrueClass \| FalseClass` | Optional | This field indicates if the BIN is valid only for POS domestic usage.<br>Possible values:<br><br>- `true`<br>- `false` |
| `gambling_allowed` | `TrueClass \| FalseClass` | Optional | This field indicates if gambling transactions are allowed on the BIN.<br>Possible values:<br><br>- `true`<br>- `false` |
| `commercial_card_level_2` | `TrueClass \| FalseClass` | Optional | This field indicates if a transaction on the instrument qualifies for level 2 interchange rates.<br>Possible values:<br><br>- `true`<br>- `false` |
| `commercial_card_level_3` | `TrueClass \| FalseClass` | Optional | This field indicates if a transaction on the instrument qualifies for level 3 interchange rates.<br>Possible values:<br><br>- `true`<br>- `false` |
| `exempt_bin` | `TrueClass \| FalseClass` | Optional | This field indicates if a transaction on the instrument qualifies for government exempt interchange fee.<br>Possible values:<br><br>- `true`<br>- `false` |
| `account_level_management` | `TrueClass \| FalseClass` | Optional | This field indicates if the BIN participates in Account Level Management (ALM).<br>Possible values:<br><br>- `true`<br>- `false` |
| `online_gambling_block` | `TrueClass \| FalseClass` | Optional | This field indicates if online gambling is blocked on the BIN.<br>Possible values:<br><br>- `true`<br>- `false` |
| `auto_substantiation` | `TrueClass \| FalseClass` | Optional | This field indicates if auto-substantiation is enabled on the BIN.<br>Possible values:<br><br>- `true`<br>- `false` |
| `flex_credential` | `TrueClass \| FalseClass` | Optional | This field indicates if the instrument is a flex credential.<br>Possible values:<br><br>- `true`<br>- `false` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
features = Features.new(
  account_funding_source: 'accountFundingSource0',
  account_funding_source_sub_type: 'accountFundingSourceSubType6',
  card_product: 'cardProduct8',
  message_type: 'messageType6',
  acceptance_level: 'acceptanceLevel8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

