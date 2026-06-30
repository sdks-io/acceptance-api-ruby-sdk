
# Amount Details 28

*This model accepts additional fields of type Object.*

## Structure

`AmountDetails28`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `total_amount` | `String` | Optional | Grand total for the order. This value cannot be negative. You can include a decimal point (.), but no other special characters.<br>Visa Acceptance truncates the amount to the correct number of decimal places.<br><br>**Note** For CTV, FDCCompass, Paymentech processors, the maximum length for this field is 12.<br><br>**Important** Some processors have specific requirements and limitations, such as maximum amounts and maximum field lengths.<br><br>If your processor supports zero amount authorizations, you can set this field to 0 for the authorization to check if the card is lost or stolen.<br><br>#### Card Present<br><br>Required to include either this field or `orderInformation.lineItems[].unitPrice` for the order.<br><br>#### Invoicing / Pay By Link<br><br>Required for creating a new invoice or payment link.<br><br>#### PIN Debit<br><br>Amount you requested for the PIN debit purchase. This value is returned for partial authorizations. The issuing bank can approve a partial amount if the balance on the debit card is less than the requested transaction amount.<br><br>Required field for PIN Debit purchase and PIN Debit credit requests.<br>Optional field for PIN Debit reversal requests.<br><br>#### GPX<br><br>This field is optional for reversing an authorization or credit; however, for all other processors, these fields are required.<br><br>#### DCC with a Third-Party Provider<br><br>Set this field to the converted amount that was returned by the DCC provider. You must include either this field or the 1st line item in the order and the specific line-order amount in your request.<br><br>#### DCC for First Data<br><br>Not used.<br><br>**Constraints**: *Maximum Length*: `19` |
| `currency` | `String` | Optional | Currency used for the order. Use the three-character [ISO Standard Currency Codes.](<br><br>#### Used by<br><br>**Authorization**<br>Required field.<br><br>**Authorization Reversal**<br>For an authorization reversal (`reversalInformation`) or a capture (`processingOptions.capture` is set to `true`), you must use the same currency that you used in your payment authorization request.<br><br>#### PIN Debit<br><br>Currency for the amount you requested for the PIN debit purchase. This value is returned for partial authorizations. The issuing bank can approve a partial amount if the balance on the debit card is less than the requested transaction amount. For the possible values, see the [ISO Standard Currency Codes](<br>Returned by PIN debit purchase.<br><br>For PIN debit reversal requests, you must use the same currency that was used for the PIN debit purchase or PIN debit credit that you are reversing.<br>For the possible values, see the [ISO Standard Currency Codes](<br><br>Required field for PIN Debit purchase and PIN Debit credit requests.<br>Optional field for PIN Debit reversal requests.<br><br>#### GPX<br><br>This field is optional for reversing an authorization or credit.<br><br>#### DCC for First Data<br><br>Your local currency.<br><br>#### Tax Calculation<br><br>Required for international tax and value added tax only.<br>Optional for U.S. and Canadian taxes.<br>Your local currency.<br><br>**Constraints**: *Maximum Length*: `3` |
| `discount_amount` | `String` | Optional | Total discount amount applied to the order.<br><br>**Constraints**: *Maximum Length*: `15` |
| `tax_amount` | `String` | Optional | Total tax amount for all the items in the order.<br><br>**Constraints**: *Maximum Length*: `12` |
| `duty_amount` | `String` | Optional | Total charges for any import or export duties included in the order.<br><br>**Constraints**: *Maximum Length*: `15` |
| `exchange_rate` | `String` | Optional | Exchange rate returned by the DCC service. Includes a decimal point and a maximum of 4 decimal places.<br><br>**Constraints**: *Maximum Length*: `13` |
| `exchange_rate_time_stamp` | `String` | Optional | Time stamp for the exchange rate. This value is returned by the DCC service.<br><br>Format: `YYYYMMDD~HH:MM`  where ~ denotes a space.<br><br>**Constraints**: *Maximum Length*: `14` |
| `settlement_currency` | `String` | Optional | This is a multicurrency-only field. It contains a 3-digit numeric code that identifies the currency used by the issuer to bill the cardholder's account.<br>This field is returned for OCT transactions.<br><br>**Constraints**: *Maximum Length*: `3` |
| `invoice_amount` | `String` | Optional | Invoice amount.<br><br>The invoice amount issued by the Merchant to the Cardholder, which includes VAT (excluding items such as TIPS or CASHBACK).<br>For transactions that do not have applicable Benefit Laws, the field may be entered as zeros.<br><br>This field is only applicable for Uruguay market.<br><br>Example: 100.00<br><br>Uruguay<br><br>The value for this field corresponds to the following data in the TC 33 capture file:<br><br>- Record: CP01 TCR9<br>- Position: 7-18<br>- Field: Invoice Amount<br><br>**Constraints**: *Maximum Length*: `12` |
| `giftwrap_amount` | `String` | Optional | giftwrap amount (RFU).<br><br>**Constraints**: *Maximum Length*: `19` |
| `handling_amount` | `String` | Optional | handling amount (RFU)<br><br>**Constraints**: *Maximum Length*: `19` |
| `shipping_amount` | `String` | Optional | shipping amount (RFU)<br><br>**Constraints**: *Maximum Length*: `19` |
| `shipping_discount_amount` | `String` | Optional | shipping discount amount (RFU)<br><br>**Constraints**: *Maximum Length*: `19` |
| `insurance_amount` | `String` | Optional | insurance amount (RFU)<br><br>**Constraints**: *Maximum Length*: `19` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
amount_details28 = AmountDetails28.new(
  total_amount: 'totalAmount6',
  currency: 'currency2',
  discount_amount: 'discountAmount4',
  tax_amount: 'taxAmount6',
  duty_amount: 'dutyAmount0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

