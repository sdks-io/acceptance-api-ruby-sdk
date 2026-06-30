
# Capture Payment Request

*This model accepts additional fields of type Object.*

## Structure

`CapturePaymentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `client_reference_information` | [`ClientReferenceInformation`](../../doc/models/client-reference-information.md) | Optional | - |
| `processing_information` | [`ProcessingInformation5`](../../doc/models/processing-information-5.md) | Optional | - |
| `payment_information` | [`PaymentInformation4`](../../doc/models/payment-information-4.md) | Optional | - |
| `order_information` | [`OrderInformation6`](../../doc/models/order-information-6.md) | Optional | - |
| `buyer_information` | [`BuyerInformation2`](../../doc/models/buyer-information-2.md) | Optional | - |
| `device_information` | [`DeviceInformation1`](../../doc/models/device-information-1.md) | Optional | - |
| `merchant_information` | [`MerchantInformation3`](../../doc/models/merchant-information-3.md) | Optional | - |
| `aggregator_information` | [`AggregatorInformation1`](../../doc/models/aggregator-information-1.md) | Optional | - |
| `point_of_sale_information` | [`PointOfSaleInformation6`](../../doc/models/point-of-sale-information-6.md) | Optional | - |
| `merchant_defined_information` | [`Array[MerchantDefinedInformation]`](../../doc/models/merchant-defined-information.md) | Optional | The object containing the custom data that the merchant defines. |
| `merchant_defined_secure_information` | [`MerchantDefinedSecureInformation2`](../../doc/models/merchant-defined-secure-information-2.md) | Optional | - |
| `installment_information` | [`InstallmentInformation2`](../../doc/models/installment-information-2.md) | Optional | - |
| `travel_information` | [`TravelInformation`](../../doc/models/travel-information.md) | Optional | - |
| `promotion_information` | [`PromotionInformation`](../../doc/models/promotion-information.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
capture_payment_request = CapturePaymentRequest.new(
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
  processing_information: ProcessingInformation5.new(
    payment_solution: 'paymentSolution6',
    reconciliation_id: 'reconciliationId4',
    link_id: 'linkId8',
    report_group: 'reportGroup4',
    visa_checkout_id: 'visaCheckoutId6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  payment_information: PaymentInformation4.new(
    customer: Customer.new(
      customer_id: 'customerId4',
      id: 'id0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    card: Card3.new(
      source_account_type: 'sourceAccountType0',
      source_account_type_details: 'sourceAccountTypeDetails0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    payment_type: PaymentType2.new(
      method: Method2.new(
        name: 'name6',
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
  ),
  order_information: OrderInformation6.new(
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
      LineItem3.new(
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

