
# Refund Capture Request

*This model accepts additional fields of type Object.*

## Structure

`RefundCaptureRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `client_reference_information` | [`ClientReferenceInformation10`](../../doc/models/client-reference-information-10.md) | Optional | - |
| `processing_information` | [`ProcessingInformation7`](../../doc/models/processing-information-7.md) | Optional | - |
| `payment_information` | [`PaymentInformation5`](../../doc/models/payment-information-5.md) | Optional | - |
| `order_information` | [`OrderInformation8`](../../doc/models/order-information-8.md) | Optional | - |
| `buyer_information` | [`BuyerInformation2`](../../doc/models/buyer-information-2.md) | Optional | - |
| `device_information` | [`DeviceInformation1`](../../doc/models/device-information-1.md) | Optional | - |
| `merchant_information` | [`MerchantInformation4`](../../doc/models/merchant-information-4.md) | Optional | - |
| `aggregator_information` | [`AggregatorInformation1`](../../doc/models/aggregator-information-1.md) | Optional | - |
| `point_of_sale_information` | [`PointOfSaleInformation8`](../../doc/models/point-of-sale-information-8.md) | Optional | - |
| `merchant_defined_information` | [`Array[MerchantDefinedInformation]`](../../doc/models/merchant-defined-information.md) | Optional | The object containing the custom data that the merchant defines. |
| `travel_information` | [`TravelInformation`](../../doc/models/travel-information.md) | Optional | - |
| `promotion_information` | [`PromotionInformation`](../../doc/models/promotion-information.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
refund_capture_request = RefundCaptureRequest.new(
  client_reference_information: ClientReferenceInformation10.new(
    code: 'Testing-VDP-Payments-Refund',
    reconciliation_id: 'reconciliationId2',
    return_reconciliation_id: 'returnReconciliationId8',
    paused_request_id: 'pausedRequestId2',
    transaction_id: 'transactionId6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  processing_information: ProcessingInformation7.new(
    action_list: [
      'actionList3',
      'actionList4'
    ],
    payment_solution: 'paymentSolution6',
    reconciliation_id: 'reconciliationId4',
    link_id: 'linkId8',
    report_group: 'reportGroup4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  payment_information: PaymentInformation5.new(
    card: Card4.new(
      number: 'number6',
      expiration_month: 'expirationMonth4',
      expiration_year: 'expirationYear0',
      type: 'type4',
      account_encoder_id: 'accountEncoderId8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    bank: Bank2.new(
      account: Account3.new(
        type: 'type0',
        number: 'number8',
        encoder_id: 'encoderId4',
        check_number: 'checkNumber6',
        check_image_reference_number: 'checkImageReferenceNumber2',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      routing_number: 'routingNumber0',
      iban: 'iban2',
      swift_code: 'swiftCode0',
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
    fluid_data: FluidData.new(
      key_serial_number: 'keySerialNumber4',
      descriptor: 'descriptor0',
      value: 'value0',
      encoding: 'encoding0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    customer: Customer.new(
      customer_id: 'customerId4',
      id: 'id0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  order_information: OrderInformation8.new(
    amount_details: AmountDetails9.new(
      total_amount: '102.21',
      currency: 'USD',
      discount_amount: 'discountAmount2',
      duty_amount: 'dutyAmount2',
      gratuity_amount: 'gratuityAmount4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    bill_to: BillTo2.new(
      title: 'title4',
      first_name: 'firstName4',
      middle_name: 'middleName6',
      last_name: 'lastName2',
      company: Company.new(
        name: 'name0',
        address1: 'address18',
        address2: 'address22',
        locality: 'locality0',
        administrative_area: 'administrativeArea6',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    ship_to: ShipTo2.new(
      administrative_area: 'administrativeArea0',
      country: 'country8',
      postal_code: 'postalCode6',
      email: 'email2',
      county: 'county8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    line_items: [
      LineItem4.new(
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
    invoice_details: InvoiceDetails4.new(
      purchase_order_number: 'purchaseOrderNumber8',
      purchase_order_date: 'purchaseOrderDate4',
      purchase_contact_name: 'purchaseContactName4',
      taxable: false,
      vat_invoice_reference_number: 'vatInvoiceReferenceNumber4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  buyer_information: BuyerInformation2.new(
    merchant_customer_id: 'merchantCustomerId4',
    vat_registration_number: 'vatRegistrationNumber0',
    date_of_birth: 'dateOfBirth2',
    gender: 'gender6',
    language: 'language2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

