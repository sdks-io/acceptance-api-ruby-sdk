
# Response Insights

*This model accepts additional fields of type Object.*

## Structure

`ResponseInsights`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `category` | `String` | Optional | Categorization of response message from processor<br><br>Possible Values:<br><br>- `ISSUER_WILL_NEVER_APPROVE`<br>- `ISSUER_CANNOT_APPROVE_AT_THIS_TIME`<br>- `ISSUER_CANNOT_APPROVE_WITH_THESE_DETAILS`<br>- `GENERIC_ERROR`<br>- `PAYMENT_INSIGHTS_INTERNAL_ERROR`<br>- `OTHERS`<br>- `PAYMENT_INSIGHTS_RESPONSE_CATEGORY_MATCH_NOT_FOUND`<br><br>**Constraints**: *Maximum Length*: `60` |
| `category_code` | `String` | Optional | Categorization Code of response message from processor<br><br>Possible Values:<br><br>- `01` : ISSUER_WILL_NEVER_APPROVE<br>- `02` : ISSUER_CANNOT_APPROVE_AT_THIS_TIME<br>- `03` : ISSUER_CANNOT_APPROVE_WITH_THESE_DETAILS<br>- `04` : GENERIC_ERROR<br>- `97` : PAYMENT_INSIGHTS_INTERNAL_ERROR<br>- `98` : OTHERS<br>- `99` : PAYMENT_INSIGHTS_RESPONSE_CATEGORY_MATCH_NOT_FOUND<br><br>**Constraints**: *Maximum Length*: `2` |
| `processor_raw_name` | `String` | Optional | Raw name of the processor used for the transaction processing, especially useful during acquirer swing to see<br>which processor transaction settled with<br><br>**Constraints**: *Maximum Length*: `40` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
response_insights = ResponseInsights.new(
  category: 'category0',
  category_code: 'categoryCode2',
  processor_raw_name: 'processorRawName8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

