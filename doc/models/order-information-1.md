
# Order Information 1

*This model accepts additional fields of type Object.*

## Structure

`OrderInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount_details` | [`AmountDetails2`](../../doc/models/amount-details-2.md) | Optional | - |
| `invoice_details` | [`InvoiceDetails2`](../../doc/models/invoice-details-2.md) | Optional | - |
| `reward_points_details` | [`RewardPointsDetails`](../../doc/models/reward-points-details.md) | Optional | - |
| `bill_to` | [`BillTo1`](../../doc/models/bill-to-1.md) | Optional | - |
| `ship_to` | [`ShipTo1`](../../doc/models/ship-to-1.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
order_information1 = OrderInformation1.new(
  amount_details: AmountDetails2.new(
    total_amount: 'totalAmount4',
    authorized_amount: 'authorizedAmount0',
    currency: 'currency0',
    settlement_amount: 'settlementAmount0',
    settlement_currency: 'settlementCurrency8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  invoice_details: InvoiceDetails2.new(
    level3_transmission_status: false,
    sales_slip_number: 98999,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  reward_points_details: RewardPointsDetails.new(
    points_before_redemption: 'pointsBeforeRedemption8',
    points_value_before_redemption: 'pointsValueBeforeRedemption0',
    points_redeemed: 'pointsRedeemed8',
    points_value_redeemed: 'pointsValueRedeemed8',
    points_after_redemption: 'pointsAfterRedemption2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  bill_to: BillTo1.new(
    first_name: 'firstName4',
    last_name: 'lastName2',
    address1: 'address16',
    address2: 'address20',
    locality: 'locality8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  ship_to: ShipTo1.new(
    firstname: 'firstname2',
    lastname: 'lastname8',
    address1: 'address12',
    address2: 'address26',
    locality: 'locality4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

