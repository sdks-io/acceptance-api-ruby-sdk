
# Score

*This model accepts additional fields of type Object.*

## Structure

`Score`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `factor_codes` | `Array[String]` | Optional | - |
| `model_used` | `String` | Optional | Name of the score model used for the transaction. If you did not include a custom model in your request,<br>this field contains the name of Visa Acceptance’s default model.<br><br>For all possible values, see the `score_model_used` field description in the _Decision Manager Using the SCMP API Developer Guide_ on the [Visa Acceptance Business Center.]( Click **Decision Manager** > **Documentation** > **Guides** > _Decision Manager Using the SCMP API Developer Guide_ (PDF link).<br><br>**Constraints**: *Maximum Length*: `255` |
| `result` | `String` | Optional | Total score calculated for this order. The value cannot be negative.<br><br>For all possible values, see the `score_score_result` field description in the _Decision Manager Using the SCMP API Developer Guide_ on the [Visa Acceptance Business Center.]( Click **Decision Manager** > **Documentation** > **Guides** > _Decision Manager Using the SCMP API Developer Guide_ (PDF link).<br><br>**Constraints**: *Maximum Length*: `255` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
score = Score.new(
  factor_codes: [
    'factorCodes4',
    'factorCodes5',
    'factorCodes6'
  ],
  model_used: 'modelUsed0',
  result: 'result6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

