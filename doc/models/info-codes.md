
# Info Codes

*This model accepts additional fields of type Object.*

## Structure

`InfoCodes`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `velocity` | `Array[String]` | Optional | List of information codes triggered by the order. These information codes were generated when you created<br>the order and product velocity rules and are returned so that you can associate them with the rules. |
| `address` | `Array[String]` | Optional | Indicates a mismatch between the customer’s billing and shipping addresses. |
| `customer_list` | `Array[String]` | Optional | Indicates that customer information is associated with transactions that are either on the negative or<br>the positive list. |
| `device_behavior` | `Array[String]` | Optional | Indicates the device behavior information code(s) returned from device fingerprinting. |
| `identity_change` | `Array[String]` | Optional | Indicates excessive identity changes. The threshold is variable depending on the identity elements being<br>compared. |
| `internet` | `Array[String]` | Optional | Indicates a problem with the customer’s email address, IP address, or billing address. |
| `phone` | `Array[String]` | Optional | Indicates a problem with the customer’s phone number. |
| `suspicious` | `Array[String]` | Optional | Indicates that the customer provided potentially suspicious information. |
| `global_velocity` | `Array[String]` | Optional | Indicates that the customer has a high purchase frequency. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
info_codes = InfoCodes.new(
  velocity: [
    'velocity8'
  ],
  address: [
    'address8'
  ],
  customer_list: [
    'customerList1',
    'customerList2'
  ],
  device_behavior: [
    'deviceBehavior9',
    'deviceBehavior8'
  ],
  identity_change: [
    'identityChange2',
    'identityChange3',
    'identityChange4'
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

