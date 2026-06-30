
# Agreement Information 9

*This model accepts additional fields of type Object.*

## Structure

`AgreementInformation9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | Identifier for the mandate.<br><br>**Constraints**: *Maximum Length*: `50` |
| `date_signed` | `String` | Optional | Date the mandate has been signed.  Format YYYYMMdd<br><br>**Constraints**: *Maximum Length*: `8` |
| `date_created` | `String` | Optional | Date the mandate has been created.  Format YYYYMMdd<br><br>**Constraints**: *Maximum Length*: `8` |
| `date_revoked` | `String` | Optional | Date the mandate has been revoked.  Format YYYYMMdd<br><br>**Constraints**: *Maximum Length*: `8` |
| `encoded_html` | `String` | Optional | Base64 encoded html string |
| `encoded_html_popup` | `String` | Optional | Base64 encoded popup html string |
| `url` | `String` | Optional | URL for redirecting the customer for creating<br>the mandate.<br><br>**Constraints**: *Maximum Length*: `2048` |
| `transaction_id` | `String` | Optional | The Billing Agreement ID returned by processor (PayPal).<br><br>**Constraints**: *Maximum Length*: `50` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
agreement_information9 = AgreementInformation9.new(
  id: 'id6',
  date_signed: 'dateSigned4',
  date_created: 'dateCreated2',
  date_revoked: 'dateRevoked4',
  encoded_html: 'encodedHtml6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

