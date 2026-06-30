# Orders

An order is a service that is used for initiating a transaction with itemized details, shipping, billing and buyer information.

```ruby
orders_api = client.orders
```

## Class Name

`OrdersApi`

## Methods

* [Create Order](../../doc/controllers/orders.md#create-order)
* [Update Order](../../doc/controllers/orders.md#update-order)


# Create Order

A create order request enables you to send the itemized details along with the order. This API can be used by merchants initiating their transactions with the create order API.

```ruby
def create_order(body)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateOrderRequest`](../../doc/models/create-order-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PtsV2CreateOrderPost201Response`](../../doc/models/pts-v2-create-order-post-201-response.md).

## Example Usage

```ruby
body = CreateOrderRequest.new

result = orders_api.create_order(body)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2CreateOrderPost400Response1Exception`](../../doc/models/pts-v2-create-order-post-400-response-1-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2CreateOrderPost502Response1Exception`](../../doc/models/pts-v2-create-order-post-502-response-1-exception.md) |


# Update Order

This API can be used in two flavours - for updating the order as well as saving the order.

```ruby
def update_order(id,
                 body)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | The ID returned from the original create order response. |
| `body` | [`UpdateOrderRequest`](../../doc/models/update-order-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PtsV2UpdateOrderPatch201Response`](../../doc/models/pts-v2-update-order-patch-201-response.md).

## Example Usage

```ruby
id = 'id0'

body = UpdateOrderRequest.new(
  order_information: OrderInformation31.new(
    amount_details: AmountDetails32.new(
      total_amount: '102.21',
      currency: 'USD'
    ),
    ship_to: ShipTo11.new(
      first_name: 'RTS',
      last_name: 'VDP',
      address1: '201 S. Division St.',
      locality: 'Ann Arbor',
      administrative_area: 'MI',
      postal_code: '48104-2201',
      country: 'US'
    ),
    additional_properties: {
      'invoiceDescription' => JSON.parse('{"productDescription":"Description of the product invoice"}')
    }
  ),
  merchant_information: MerchantInformation17.new(
    merchant_descriptor: MerchantDescriptor11.new(
      name: 'Merchant1',
      email: 'merchant1@gmail.com'
    )
  ),
  payment_information: PaymentInformation28.new(
    payment_type: PaymentType19.new(
      name: 'ewallet',
      method: Method19.new(
        name: 'payPal'
      )
    )
  )
)

result = orders_api.update_order(
  id,
  body
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2UpdateOrderPatch400Response1Exception`](../../doc/models/pts-v2-update-order-patch-400-response-1-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2UpdateOrderPatch502Response1Exception`](../../doc/models/pts-v2-update-order-patch-502-response-1-exception.md) |

