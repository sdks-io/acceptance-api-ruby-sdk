
# Tokenized Payment Method 2

*This model accepts additional fields of type Object.*

## Structure

`TokenizedPaymentMethod2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `description` | `String` | Optional | Description of the vaulted payment method shown to the buyer during checkout and in their PayPal account.<br><br>**Constraints**: *Maximum Length*: `128` |
| `usage_pattern` | `String` | Optional | Indicates how the merchant will primarily use the vaulted payment method. Valid values:<br><br>- “IMMEDIATE”: For on-demand, instant payments. These payments are variable in both amount and frequency and will be used to pay for goods or services before they are rendered to the buyer<br>- “DEFERRED”: For post-pay payments; that is, payments for goods or services that have already been rendered to the buyer<br>- “RECURRING_PREPAID”: For recurring payments before services are rendered.<br>- “RECURRING_POSTPAID”: For recurring payments after services are rendered.<br>- “THRESHOLD_PREPAID”: For payments when a pre-defined threshold is reached before services are rendered.<br>- “THRESHOLD_POSTPAID”: For payments when a pre-defined threshold is reached after services are rendered.<br><br>**Constraints**: *Maximum Length*: `30` |
| `usage_type` | `String` | Optional | Indicates the type of vaulting relationship. Valid values:<br><br>- “MERCHANT”: Single merchant relationship.<br>- “PLATFORM”: Platform hosting multiple merchants.<br><br>**Constraints**: *Maximum Length*: `255` |
| `allow_multiple_tokens` | `TrueClass \| FalseClass` | Optional | Create multiple payment tokens for the same payer, merchant/platform combination. This helps to identify customers distinctly even though they may share the same PayPal account. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
tokenized_payment_method2 = TokenizedPaymentMethod2.new(
  description: 'description4',
  usage_pattern: 'usagePattern2',
  usage_type: 'usageType4',
  allow_multiple_tokens: false,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

