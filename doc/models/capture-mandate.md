
# Capture Mandate

*This model accepts additional fields of type Object.*

## Structure

`CaptureMandate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `billing_type` | `String` | Optional | Configure Unified Checkout to capture billing address information.<br><br>Possible values:<br><br>- FULL: Capture complete billing address information.<br>- PARTIAL: Capture first name, last name, country and postal/zip code only.<br>- NONE: Capture only first name and last name.<br><br>**Constraints**: *Maximum Length*: `25` |
| `request_email` | `TrueClass \| FalseClass` | Optional | Configure Unified Checkout to capture customer email address.<br><br>Possible values:<br><br>- True<br>- False |
| `request_phone` | `TrueClass \| FalseClass` | Optional | Configure Unified Checkout to capture customer phone number.<br><br>Possible values:<br><br>- True<br>- False |
| `request_shipping` | `TrueClass \| FalseClass` | Optional | Configure Unified Checkout to capture customer shipping details.<br><br>Possible values:<br><br>- True<br>- False |
| `ship_to_countries` | `Array[String]` | Optional | List of countries available to ship to.  <br>Use the two-character ISO Standard Country Codes.<br><br>**Constraints**: *Maximum Length*: `2` |
| `show_accepted_network_icons` | `TrueClass \| FalseClass` | Optional | Configure Unified Checkout to display the list of accepted card networks beneath the payment button<br><br>Possible values:<br><br>- True<br>- False |
| `show_confirmation_step` | `TrueClass \| FalseClass` | Optional | Configure Unified Checkout to display the final confirmation screen when using Click to Pay.<br><br>Where 'BillingType'= NONE and 'requestShipping'= FALSE and the customer is using an existing Click to Pay card as their chosen payment method, a final confirmation screen can be removed allowing the customer to check out as soon as they have selected their payment method from within their Click to Pay card tray.<br><br>Possible values:<br><br>- True<br>- False |
| `request_save_card` | `TrueClass \| FalseClass` | Optional | Configure Unified Checkout to display the "Save card for future use" checkbox.<br><br><br>Configurable check box that will show in a Manual card entry flow to allow a Cardholder to give consent to store their manually entered credential with the Merchant that they are paying.<br><br>Applicable when manually entering the details and not enrolling in Click to Pay.<br><br>Possible values:<br><br>- True<br>- False<br><br><br><br>**Use Cases:**<br><br>**Offer consumers option to save their card in Unified Checkout:**<br><br>- Include the captureMandate.requestSaveCard field in the capture context request and set it to true.<br>- When set to true, this will show a checkbox with the message ‘Save card for future use’ in Unified Checkout.<br>- When selected this provides a response in both the Transient Token and Get Credentials API response.<br><br><br><br>**Do not offer consumers the option to save their card in Unified Checkout:**<br><br>- Include the captureMandate.requestSaveCard field in the capture context request and set it to false OR omit the field from the capture context request.<br>- When set to false, the save card option is not shown to consumers when manually entering card details. |
| `combo_card` | `TrueClass \| FalseClass` | Optional | Configure Unified Checkout to display combo card at checkout.<br><br><br>A combo debit/credit card is a single card that functions both as a Debit/Credit card.<br>Unified Checkout / Click to Pay Drop-in UI allows the Cardholder to choose whether they would like the transaction to be paid for using either debit or credit card.<br>**Important:** This is applicable to Visa cards only.<br><br>Possible values:<br><br>- True<br>- False<br><br><br><br>**Use Cases:**<br><br>**Offer Combo Card at Checkout:**<br><br>- Include the captureMandate.comboCard field in the capture context request and set it to true.<br>- When set to true, Combo Card selection is shown at checkout <br><br><br><br>**Do not offer Combo Card at Checkout:**<br><br>- Include the captureMandate.comboCard field in the capture context request and set it to false OR omit the field from the capture context request.<br>- The Combo Card selection is not shown at checkout. |
| `cpf` | `TrueClass \| FalseClass` | Optional | Configure Unified Checkout to display and capture the CPF number (Cadastro de Pessoas Físicas).  The CPF number is a unique 11-digit identifier issued to Brazilian citizens and residents for tax purposes.<br><br>Possible values:<br><br>- True<br>- False<br><br><br><br>This field is optional.  <br>If set to true the field is required.<br>If set to false the field is optional.<br>If the field is not included in the capture context then it is not captured.<br><br><br><br>**Important:**<br><br>- If PANENTRY is specified in the allowedPaymentTypes field, the CPF number will be displayed in Unified Checkout regardless of what card number is entered.<br>- If CLICKTOPAY is specified in the allowedPaymentTypes field, the CPF number will be displayed in Unified Checkout only when a Visa Click To Pay card is entered. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
capture_mandate = CaptureMandate.new(
  billing_type: 'FULL',
  request_email: false,
  request_phone: false,
  request_shipping: false,
  ship_to_countries: [
    'shipToCountries3',
    'shipToCountries2',
    'shipToCountries1'
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

