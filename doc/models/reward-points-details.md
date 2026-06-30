
# Reward Points Details

*This model accepts additional fields of type Object.*

## Structure

`RewardPointsDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `points_before_redemption` | `String` | Optional | Loyalty points total balance before redemption.<br>For Example: Points, such as 100<br><br>**Constraints**: *Maximum Length*: `10` |
| `points_value_before_redemption` | `String` | Optional | The total value of loyalty points before redemption in the default currency. Max characters is 12 excluding the "." symbol<br>For Example: Points, such as 20.00<br><br>**Constraints**: *Maximum Length*: `12` |
| `points_redeemed` | `String` | Optional | Number of loyalty points that were redeemed.<br>For Example: Points, such as 100<br><br>**Constraints**: *Maximum Length*: `10` |
| `points_value_redeemed` | `String` | Optional | The value of the loyalty points that were redeemed in the default currency. Max characters is 12 excluding the "." symbol<br>For Example: Points, such as 100.00<br><br>**Constraints**: *Maximum Length*: `12` |
| `points_after_redemption` | `String` | Optional | Loyalty Points remaining total balance after redemption.<br>For Example: Points, such as 20.00<br><br>**Constraints**: *Maximum Length*: `10` |
| `points_value_after_redemption` | `String` | Optional | The value of the remaining loyalty points after redumption in the default currency. Max characters is 12 excluding the "." symbol<br>For Example: Points, such as 20.00<br><br>**Constraints**: *Maximum Length*: `12` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
reward_points_details = RewardPointsDetails.new(
  points_before_redemption: 'pointsBeforeRedemption0',
  points_value_before_redemption: 'pointsValueBeforeRedemption2',
  points_redeemed: 'pointsRedeemed0',
  points_value_redeemed: 'pointsValueRedeemed0',
  points_after_redemption: 'pointsAfterRedemption4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

