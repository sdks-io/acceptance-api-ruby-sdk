
# Create Payment Request

*This model accepts additional fields of type Object.*

## Structure

`CreatePaymentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `client_reference_information` | [`ClientReferenceInformation`](../../doc/models/client-reference-information.md) | Optional | - |
| `processing_information` | [`ProcessingInformation`](../../doc/models/processing-information.md) | Optional | - |
| `issuer_information` | [`IssuerInformation`](../../doc/models/issuer-information.md) | Optional | - |
| `payment_information` | [`PaymentInformation`](../../doc/models/payment-information.md) | Optional | - |
| `order_information` | [`OrderInformation`](../../doc/models/order-information.md) | Optional | - |
| `buyer_information` | [`BuyerInformation`](../../doc/models/buyer-information.md) | Optional | - |
| `sender_information` | [`SenderInformation`](../../doc/models/sender-information.md) | Optional | - |
| `recipient_information` | [`RecipientInformation`](../../doc/models/recipient-information.md) | Optional | - |
| `device_information` | [`DeviceInformation`](../../doc/models/device-information.md) | Optional | - |
| `merchant_information` | [`MerchantInformation`](../../doc/models/merchant-information.md) | Optional | - |
| `aggregator_information` | [`AggregatorInformation`](../../doc/models/aggregator-information.md) | Optional | - |
| `consumer_authentication_information` | [`ConsumerAuthenticationInformation`](../../doc/models/consumer-authentication-information.md) | Optional | - |
| `point_of_sale_information` | [`PointOfSaleInformation`](../../doc/models/point-of-sale-information.md) | Optional | - |
| `merchant_defined_information` | [`Array[MerchantDefinedInformation]`](../../doc/models/merchant-defined-information.md) | Optional | The object containing the custom data that the merchant defines. |
| `merchant_defined_secure_information` | [`MerchantDefinedSecureInformation2`](../../doc/models/merchant-defined-secure-information-2.md) | Optional | - |
| `installment_information` | [`InstallmentInformation`](../../doc/models/installment-information.md) | Optional | - |
| `travel_information` | [`TravelInformation`](../../doc/models/travel-information.md) | Optional | - |
| `health_care_information` | [`HealthCareInformation`](../../doc/models/health-care-information.md) | Optional | - |
| `promotion_information` | [`PromotionInformation`](../../doc/models/promotion-information.md) | Optional | - |
| `token_information` | [`TokenInformation`](../../doc/models/token-information.md) | Optional | - |
| `invoice_details` | [`InvoiceDetails13`](../../doc/models/invoice-details-13.md) | Optional | - |
| `processor_information` | [`ProcessorInformation5`](../../doc/models/processor-information-5.md) | Optional | - |
| `agreement_information` | [`AgreementInformation`](../../doc/models/agreement-information.md) | Optional | - |
| `risk_information` | [`RiskInformation3`](../../doc/models/risk-information-3.md) | Optional | - |
| `acquirer_information` | [`AcquirerInformation`](../../doc/models/acquirer-information.md) | Optional | - |
| `recurring_payment_information` | [`RecurringPaymentInformation2`](../../doc/models/recurring-payment-information-2.md) | Optional | - |
| `unscheduled_payment_information` | [`UnscheduledPaymentInformation`](../../doc/models/unscheduled-payment-information.md) | Optional | - |
| `hosted_payment_information` | [`HostedPaymentInformation`](../../doc/models/hosted-payment-information.md) | Optional | - |
| `watchlist_screening_information` | [`WatchlistScreeningInformation`](../../doc/models/watchlist-screening-information.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
create_payment_request = CreatePaymentRequest.new(
  client_reference_information: ClientReferenceInformation.new(
    code: 'TC50171_3',
    reconciliation_id: 'reconciliationId2',
    paused_request_id: 'pausedRequestId2',
    transaction_id: 'transactionId6',
    comments: 'comments2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  processing_information: ProcessingInformation.new(
    action_list: [
      'actionList3',
      'actionList4'
    ],
    enable_escrow_option: false,
    action_token_types: [
      'actionTokenTypes2',
      'actionTokenTypes3'
    ],
    bin_source: 'binSource8',
    capture: false,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  issuer_information: IssuerInformation.new(
    discretionary_data: 'discretionaryData8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  payment_information: PaymentInformation.new(
    card: Card.new(
      number: '5555555555554444',
      expiration_month: '12',
      expiration_year: '2031',
      type: '002',
      use_as: 'useAs8',
      security_code: '123',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    tokenized_card: TokenizedCard.new(
      number: 'number2',
      expiration_month: 'expirationMonth0',
      expiration_year: 'expirationYear4',
      type: 'type0',
      cryptogram: 'cryptogram0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    tokenized_payment_method: TokenizedPaymentMethod.new(
      id: 'id0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    direct_debit: DirectDebit.new(
      mandate: Mandate.new(
        clearing_date: 'clearingDate6',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    fluid_data: FluidData.new(
      key_serial_number: 'keySerialNumber4',
      descriptor: 'descriptor0',
      value: 'value0',
      encoding: 'encoding0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  order_information: OrderInformation.new(
    amount_details: AmountDetails.new(
      gift_wrap_amount: 'giftWrapAmount6',
      invoice_amount: 'invoiceAmount2',
      total_amount: '102.21',
      sub_total_amount: 'subTotalAmount0',
      currency: 'USD',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    bill_to: BillTo.new(
      first_name: 'RTS',
      last_name: 'VDP',
      middle_name: 'middleName6',
      name_suffix: 'nameSuffix8',
      title: 'title4',
      address1: '201 S. Division St.',
      locality: 'Ann Arbor',
      administrative_area: 'MI',
      postal_code: '48104-2201',
      country: 'US',
      district: 'MI',
      building_number: '123',
      email: 'test@cybs.com',
      phone_number: '999999999',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    ship_to: ShipTo.new(
      title: 'title0',
      first_name: 'firstName0',
      middle_name: 'middleName2',
      last_name: 'lastName8',
      address1: 'address12',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    line_items: [
      LineItem.new(
        product_code: 'productCode4',
        product_name: 'productName8',
        product_sku: 'productSku8',
        quantity: 132,
        unit_price: 'unitPrice8',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      )
    ],
    invoice_details: InvoiceDetails.new(
      invoice_number: 'invoiceNumber8',
      barcode_number: 'barcodeNumber8',
      expiration_date: 'expirationDate2',
      purchase_order_number: 'purchaseOrderNumber8',
      purchase_order_date: 'purchaseOrderDate4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

