
# Hosted Payment Information

*This model accepts additional fields of type Object.*

## Structure

`HostedPaymentInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `host_name` | `String` | Optional | The title of the hosted payment page, displayed in the browser’s tab. If<br>not set, defaults to the title set in the merchant configuration.<br><br>**Constraints**: *Maximum Length*: `255` |
| `ip_address` | `String` | Optional | URL of the merchant’s logo to be displayed in Klarna’s hosted payment<br>page. If not set, defaults to the logo set in the merchant configuration.<br><br>**Constraints**: *Maximum Length*: `255` |
| `user_agent` | [`UserAgent2`](../../doc/models/user-agent-2.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
hosted_payment_information = HostedPaymentInformation.new(
  host_name: 'hostName4',
  ip_address: 'ipAddress0',
  user_agent: UserAgent2.new(
    url: 'url0',
    width: 200,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

