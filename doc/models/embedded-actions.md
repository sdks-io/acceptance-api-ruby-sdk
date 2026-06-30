
# Embedded Actions

Contains embedded actions, that includes status and response for every actions in the list.

*This model accepts additional fields of type Object.*

## Structure

`EmbeddedActions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `capture` | [`Capture1`](../../doc/models/capture-1.md) | Optional | - |
| `decision` | [`Decision`](../../doc/models/decision.md) | Optional | - |
| `consumer_authentication` | [`Consumerauthentication`](../../doc/models/consumerauthentication.md) | Optional | - |
| `validate_consumer_authentication` | [`Validateconsumerauthentication`](../../doc/models/validateconsumerauthentication.md) | Optional | - |
| `watchlist_screening` | [`Watchlistscreening`](../../doc/models/watchlistscreening.md) | Optional | - |
| `token_create` | [`Tokencreate`](../../doc/models/tokencreate.md) | Optional | - |
| `token_update` | [`Tokenupdate`](../../doc/models/tokenupdate.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
embedded_actions = EmbeddedActions.new(
  capture: Capture1.new(
    status: 'status8',
    reason: 'reason4',
    message: 'message0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  decision: Decision.new(
    status: 'status4',
    reason: 'reason8',
    message: 'message2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  consumer_authentication: Consumerauthentication.new(
    status: 'status0',
    reason: 'reason4',
    message: 'message8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  validate_consumer_authentication: Validateconsumerauthentication.new(
    status: 'status8',
    reason: 'reason2',
    message: 'message6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  watchlist_screening: Watchlistscreening.new(
    status: 'status8',
    reason: 'reason4',
    message: 'message0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

