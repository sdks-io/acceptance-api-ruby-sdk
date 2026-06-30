
# Service Fee Descriptor

*This model accepts additional fields of type Object.*

## Structure

`ServiceFeeDescriptor`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | Name of the service provider that is collecting the service fee. The service provider name must consist of<br>3, 7, or 12 characters followed by an asterisk (*). This value must also include the words “Service Fee.”<br><br>When you include more than one consecutive space, extra spaces are removed. Use one of the following formats<br>for this value:<br><br>- <3-character name>*Service Fee<br>- <7-character name>*Service Fee<br>- <12-character name>*Service Fee<br><br>When payments are made in installments, this value must also include installment information such as<br>“1 of 5” or “3 of 7.” For installment payments, use one of the following formats for this value:<br><br>- <3-character name>*Service Fee*<N> of <M><br>- <7-character name>*Service Fee*<N> of <M><br>- <12-character name>*Service Fee*<N> of <M><br><br>where <N> is the payment number and <M> is the total number of payments.<br><br>When you do not include this value in your request, Visa Acceptance uses the value that is in your Visa Acceptance<br>account.<br><br>This value might be displayed on the cardholder’s statement.<br><br>**Constraints**: *Maximum Length*: `22` |
| `contact` | `String` | Optional | Contact information for the service provider that is collecting the service fee. when you include more than one<br>consecutive space, extra spaces are removed.<br><br>When you do not include this value in your request, Visa Acceptance uses the value that is in your Visa Acceptance account.<br><br>This value might be displayed on the cardholder’s statement.<br><br>**Constraints**: *Maximum Length*: `11` |
| `state` | `String` | Optional | State or territory in which the service provider is located.<br><br>When you do not include this value in your request, Visa Acceptance uses the value that is in your Visa Acceptance account.<br><br>This value might be displayed on the cardholder’s statement.<br><br>**Constraints**: *Maximum Length*: `20` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
service_fee_descriptor = ServiceFeeDescriptor.new(
  name: 'name8',
  contact: 'contact4',
  state: 'state4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

