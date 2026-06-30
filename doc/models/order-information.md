
# Order Information

*This model accepts additional fields of type Object.*

## Structure

`OrderInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount_details` | [`AmountDetails`](../../doc/models/amount-details.md) | Optional | - |
| `bill_to` | [`BillTo`](../../doc/models/bill-to.md) | Optional | - |
| `ship_to` | [`ShipTo`](../../doc/models/ship-to.md) | Optional | - |
| `line_items` | [`Array[LineItem]`](../../doc/models/line-item.md) | Optional | - |
| `invoice_details` | [`InvoiceDetails`](../../doc/models/invoice-details.md) | Optional | - |
| `shipping_details` | [`ShippingDetails2`](../../doc/models/shipping-details-2.md) | Optional | - |
| `returns_accepted` | `TrueClass \| FalseClass` | Optional | This is only needed when you are requesting both payment and DM service at same time.<br><br>Boolean that indicates whether returns are accepted for this order.<br>This field can contain one of the following values:<br><br>- true: Returns are accepted for this order.<br>- false: Returns are not accepted for this order. |
| `is_cryptocurrency_purchase` | `String` | Optional | #### Visa Platform Connect :<br><br>This API will contain the Flag that specifies whether the payment is for the purchase of cryptocurrency.<br>Additional values to add :<br>This API will contain the Flag that specifies whether the payment is for the purchase of cryptocurrency.<br>valid values are<br><br>- Y/y, true<br>- N/n, false |
| `cutoff_date_time` | `String` | Optional | Starting date and time for an event or a journey that is independent of which transportation mechanism, in UTC. The cutoffDateTime will supersede travelInformation.transit.airline.legs[].departureDate and travelInformation.transit.airline.legs[].departureTime if these fields are supplied in the request.<br>Format: YYYY-MM-DDThh:mm:ssZ. Example 2016-08-11T22:47:57Z equals August 11, 2016, at 22:47:57 (10:47:57 p.m.). The T separates the date and the time. The Z indicates UTC. |
| `pre_order` | `String` | Optional | Indicates whether cardholder is placing an order with a future availability or release date.<br>This field can contain one of these values:<br><br>- MERCHANDISE_AVAILABLE: Merchandise available<br>- FUTURE_AVAILABILITY: Future availability |
| `pre_order_date` | `String` | Optional | Expected date that a pre-ordered purchase will be available. Format: YYYYMMDD<br><br>**Constraints**: *Maximum Length*: `10` |
| `reordered` | `TrueClass \| FalseClass` | Optional | Indicates whether the cardholder is reordering previously purchased merchandise.<br>This field can contain one of these values:<br><br>- false: First time ordered<br>- true: Reordered |
| `total_offers_count` | `String` | Optional | Total number of articles/items in the order as a numeric decimal count.<br>Possible values: 00 - 99<br><br>**Constraints**: *Maximum Length*: `2` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
order_information = OrderInformation.new(
  amount_details: AmountDetails.new(
    gift_wrap_amount: 'giftWrapAmount6',
    invoice_amount: 'invoiceAmount2',
    total_amount: 'totalAmount4',
    sub_total_amount: 'subTotalAmount0',
    currency: 'currency0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  bill_to: BillTo.new(
    first_name: 'firstName4',
    last_name: 'lastName2',
    middle_name: 'middleName6',
    name_suffix: 'nameSuffix8',
    title: 'title4',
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
    ),
    LineItem.new(
      product_code: 'productCode4',
      product_name: 'productName8',
      product_sku: 'productSku8',
      quantity: 132,
      unit_price: 'unitPrice8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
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
)
```

