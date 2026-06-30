
# Risk Information 1

Contains the result of risk assessment.

*This model accepts additional fields of type Object.*

## Structure

`RiskInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `profile` | [`Profile1`](../../doc/models/profile-1.md) | Optional | - |
| `rules` | [`Array[Rule]`](../../doc/models/rule.md) | Optional | - |
| `info_codes` | [`InfoCodes`](../../doc/models/info-codes.md) | Optional | - |
| `velocity` | [`Velocity`](../../doc/models/velocity.md) | Optional | - |
| `case_priority` | `Integer` | Optional | You receive this field only if you subscribe to the Enhanced Case Management service. The priority level ranges from 1 (highest) to 5 (lowest); the default value is 3. If you do not assign a priority to your rules or to your profiles, the default value is given to the order.<br><br>For all possible values, see the `decision_case_priority` field description in the _Decision Manager Using the SCMP API Developer Guide_ on the [Visa Acceptance Business Center.]( Click **Decision Manager** > **Documentation** > **Guides** > _Decision Manager Using the SCMP API Developer Guide_ (PDF link). |
| `local_time` | `String` | Optional | The customer's local time (`hh:mm:ss`), which is calculated from the transaction request time and the<br>customer's billing address.<br><br>For details, see the `score_time_local` field description in the _Decision Manager Using the SCMP API Developer Guide_ on the [Visa Acceptance Business Center.](<br><br>**Constraints**: *Maximum Length*: `255` |
| `score` | [`Score`](../../doc/models/score.md) | Optional | - |
| `ip_address` | [`IpAddress2`](../../doc/models/ip-address-2.md) | Optional | - |
| `providers` | `Hash[String, String]` | Optional | Name of the 3rd party provider, for example, Emailage.<br>For all possible values, see the `decision_provider_#_name` field description in the _Decision Manager Using the SCMP API Developer Guide_ on the [Visa Acceptance Business Center.]( Click **Decision Manager** > **Documentation** > **Guides** > _Decision Manager Using the SCMP API Developer Guide_ (PDF link). |
| `travel` | [`Travel`](../../doc/models/travel.md) | Optional | - |
| `processor_results` | [`ProcessorResults`](../../doc/models/processor-results.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
risk_information1 = RiskInformation1.new(
  profile: Profile1.new(
    name: 'name0',
    desination_queue: 'desinationQueue6',
    selector_rule: 'selectorRule8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  rules: [
    Rule.new(
      name: 'name8',
      decision: 'decision4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    Rule.new(
      name: 'name8',
      decision: 'decision4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  info_codes: InfoCodes.new(
    velocity: [
      'velocity8',
      'velocity9',
      'velocity0'
    ],
    address: [
      'address8',
      'address9',
      'address0'
    ],
    customer_list: [
      'customerList1'
    ],
    device_behavior: [
      'deviceBehavior1'
    ],
    identity_change: [
      'identityChange2',
      'identityChange3'
    ],
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  velocity: Velocity.new(
    morphing: [
      Morphing.new(
        count: 234,
        field_name: 'fieldName4',
        information_code: 'informationCode8',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      Morphing.new(
        count: 234,
        field_name: 'fieldName4',
        information_code: 'informationCode8',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      )
    ],
    address: [
      'address0'
    ],
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  case_priority: 216,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

