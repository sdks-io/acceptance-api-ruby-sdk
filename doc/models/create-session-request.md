
# Create Session Request

*This model accepts additional fields of type Object.*

## Structure

`CreateSessionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `client_reference_information` | [`ClientReferenceInformation26`](../../doc/models/client-reference-information-26.md) | Optional | - |
| `processing_information` | [`ProcessingInformation23`](../../doc/models/processing-information-23.md) | Optional | - |
| `payment_information` | [`PaymentInformation22`](../../doc/models/payment-information-22.md) | Optional | - |
| `order_information` | [`OrderInformation26`](../../doc/models/order-information-26.md) | Optional | - |
| `buyer_information` | [`BuyerInformation9`](../../doc/models/buyer-information-9.md) | Optional | - |
| `device_information` | [`DeviceInformation7`](../../doc/models/device-information-7.md) | Optional | - |
| `merchant_information` | [`MerchantInformation14`](../../doc/models/merchant-information-14.md) | Optional | - |
| `user_interface` | [`UserInterface`](../../doc/models/user-interface.md) | Optional | - |
| `merchant_defined_information` | [`Array[MerchantDefinedInformation]`](../../doc/models/merchant-defined-information.md) | Optional | The object containing the custom data that the merchant defines. |
| `agreement_information` | [`AgreementInformation10`](../../doc/models/agreement-information-10.md) | Optional | - |
| `travel_information` | [`TravelInformation6`](../../doc/models/travel-information-6.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
create_session_request = CreateSessionRequest.new(
  client_reference_information: ClientReferenceInformation26.new(
    code: 'code4',
    reconciliation_id: 'reconciliationId2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  processing_information: ProcessingInformation23.new(
    session_type: 'sessionType2',
    payment_flow_mode: 'paymentFlowMode6',
    action_list: [
      'actionList3',
      'actionList4'
    ],
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  payment_information: PaymentInformation22.new(
    card: Card10.new(
      number: 'number6',
      expiration_month: 'expirationMonth4',
      expiration_year: 'expirationYear0',
      type: 'type4',
      security_code: 'securityCode2',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    bank: Bank11.new(
      swift_code: 'swiftCode0',
      account: Account12.new(
        number: 'number8',
        iban: 'iban4',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    e_wallet: EWallet9.new(
      funding_source: 'fundingSource2',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    options: Options1.new(
      id: 'id2',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    payment_type: PaymentType.new(
      name: 'name6',
      sub_type_name: 'subTypeName0',
      method: Method.new(
        name: 'name6',
        type: 'type4',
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
  order_information: OrderInformation26.new(
    bill_to: BillTo12.new(
      name: 'name8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    ship_to: ShipTo9.new(
      email: 'email2',
      title: 'title0',
      first_name: 'firstName0',
      middle_name: 'middleName2',
      last_name: 'lastName8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    amount_details: AmountDetails28.new(
      total_amount: 'totalAmount4',
      currency: 'currency0',
      discount_amount: 'discountAmount2',
      tax_amount: 'taxAmount8',
      duty_amount: 'dutyAmount2',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    line_items: [
      LineItem7.new(
        product_sku: 'productSku8',
        product_name: 'productName8',
        quantity: 132,
        unit_price: 'unitPrice8',
        discount_amount: 'discountAmount4',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      )
    ],
    invoice_details: InvoiceDetails12.new(
      cost_center: 'costCenter6',
      product_description: 'productDescription6',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  buyer_information: BuyerInformation9.new(
    date_of_birth: 'dateOfBirth2',
    gender: 'gender6',
    language: 'language2',
    note_to_seller: 'noteToSeller4',
    personal_identification: [
      PersonalIdentification2.new(
        id: 'id8',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      PersonalIdentification2.new(
        id: 'id8',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      PersonalIdentification2.new(
        id: 'id8',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      )
    ],
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

