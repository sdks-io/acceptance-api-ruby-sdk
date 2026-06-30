
# Processing Information 52

*This model accepts additional fields of type Object.*

## Structure

`ProcessingInformation52`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bin_source` | `String` | Optional | Bin Source File Identifier.<br>Possible values:<br><br>- itmx<br>- rupay |
| `industry_data_type` | `String` | Optional | Indicates that the transaction includes industry-specific data.<br><br>Possible Values:<br><br>- `airline`<br>- `restaurant`<br>- `lodging`<br>- `auto_rental`<br>- `transit`<br>- `healthcare_medical`<br>- `healthcare_transit`<br>- `transit`<br><br>#### Card Present, Airlines and Auto Rental<br><br>You must set this field to `airline` in order for airline data to be sent to the processor. For example, if this<br>field is not set to `airline` or is not included in the request, no airline data is sent to the processor.<br><br>You must set this field to `restaurant` in order for restaurant data to be sent to the processor. When this field<br>is not set to `restaurant` or is not included in the request, no restaurant data is sent to the processor.<br><br>You must set this field to `auto_rental` in order for auto rental data to be sent to the processor. For example, if this<br>field is not set to `auto_rental` or is not included in the request, no auto rental data is sent to the processor.<br><br>Restaurant data is supported only on Visa Acceptance through VisaNet.<br><br>**Constraints**: *Maximum Length*: `20` |
| `payment_solution` | `String` | Optional | Type of digital payment solution for the transaction.<br><br>**Constraints**: *Maximum Length*: `50` |
| `commerce_indicator` | `String` | Optional | Type of transaction. Some payment card companies use this information when determining discount rates.<br><br>#### Used by<br><br>**Authorization**<br>Required payer authentication transactions; otherwise, optional.<br>**Credit**<br>Required for standalone credits on Chase Paymentech solutions; otherwise, optional.<br><br>The list of valid values in this field depends on your processor.<br><br>#### Ingenico ePayments<br><br>When you omit this field for Ingenico ePayments, the processor uses the default transaction type they have on file for you instead of the default value<br><br>#### Card Present<br><br>You must set this field to `retail`. This field is required for a card-present transaction. Note that this should ONLY be<br>used when the cardholder and card are present at the time of the transaction.<br>For all keyed transactions originated from a POS terminal where the cardholder and card are not present, commerceIndicator<br>should be submitted as “moto"<br><br>**Constraints**: *Maximum Length*: `20` |
| `commerce_indicator_label` | `String` | Optional | Type of transaction. Some payment card companies use this information when determining discount rates.<br><br>#### Used by<br><br>**Authorization**<br>Required payer authentication transactions; otherwise, optional.<br>**Credit**<br>Required for standalone credits on Chase Paymentech solutions; otherwise, optional.<br><br>The list of valid values in this field depends on your processor.<br><br>#### Ingenico ePayments<br><br>When you omit this field for Ingenico ePayments, the processor uses the default transaction type they have on file for you<br>instead of the default value<br><br>#### Card Present<br><br>You must set this field to `retail`. This field is required for a card-present transaction. Note that this should ONLY be<br>used when the cardholder and card are present at the time of the transaction.<br>For all keyed transactions originated from a POS terminal where the cardholder and card are not present, commerceIndicator<br>should be submitted as `moto`<br><br>**Constraints**: *Maximum Length*: `20` |
| `business_application_id` | `String` | Optional | Required for AFT and OCT transactions.<br><br>Given below is a list of all the BAI values available. However, the processors may support only few specific BAI values.<br><br>- AA : Account-to-account<br>- BB : Supplier Payments<br>- BI : Bank-Initiated P2P Money Transfer<br>- BP : Non-Card Bill Pay/Bill Pay<br>- CD : Cash Deposit<br>- CP : Credit card Bill Payment<br>- FD : Funds disbursement<br>- FT : Funds transfer<br>- GD : Government Disbursement<br>- GP : Gambling payout (non-online gambling)<br>- LO : Loyalty credits and rebates<br>- MD : Merchant Settlement<br>- OG : Online Gambling Payout<br>- PD : Payroll and pension disbursement<br>- PP : Person-to-Person or Peer-to-Peer<br>- TU : Top up, prepaid load<br>- WT : Digital wallet |
| `authorization_options` | [`AuthorizationOptions6`](../../doc/models/authorization-options-6.md) | Optional | - |
| `bank_transfer_options` | [`BankTransferOptions21`](../../doc/models/bank-transfer-options-21.md) | Optional | - |
| `capture_options` | [`CaptureOptions3`](../../doc/models/capture-options-3.md) | Optional | - |
| `reconciliation_id` | `String` | Optional | Reference number for the transaction.<br>Depending on how your Visa Acceptance account is configured, this value could either be provided in the API request or generated by Visa Acceptance.<br>The actual value used in the request to the processor is provided back to you by Visa Acceptance in the response.<br><br>**Constraints**: *Maximum Length*: `60` |
| `japan_payment_options` | [`JapanPaymentOptions2`](../../doc/models/japan-payment-options-2.md) | Optional | - |
| `validation_level` | `Integer` | Optional | Enter 1 for routing and account number validation. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
processing_information52 = ProcessingInformation52.new(
  bin_source: 'binSource6',
  industry_data_type: 'industryDataType0',
  payment_solution: 'paymentSolution8',
  commerce_indicator: 'commerceIndicator2',
  commerce_indicator_label: 'commerceIndicatorLabel0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

