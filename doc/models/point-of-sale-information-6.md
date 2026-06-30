
# Point of Sale Information 6

*This model accepts additional fields of type Object.*

## Structure

`PointOfSaleInformation6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `emv` | [`Emv6`](../../doc/models/emv-6.md) | Optional | - |
| `amex_capn_data` | `String` | Optional | Point-of-sale details for the transaction. This value is returned only for **American Express Direct**.<br>Visa Acceptance generates this value, which consists of a series of codes that identify terminal capability,<br>security data, and specific conditions present at the time the transaction occurred. To comply with the CAPN<br>requirements, this value must be included in all subsequent follow-on requests, such as captures and follow-on<br>credits.<br><br>When you perform authorizations, captures, and credits through Visa Acceptance, Visa Acceptance passes this value from<br>the authorization service to the subsequent services for you. However, when you perform authorizations through<br>Visa Acceptance and perform subsequent services through other financial institutions, you must ensure that your<br>requests for captures and credits include this value.<br><br>**Constraints**: *Maximum Length*: `15` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
point_of_sale_information6 = PointOfSaleInformation6.new(
  emv: Emv6.new(
    tags: 'tags4',
    fallback: false,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  amex_capn_data: 'amexCapnData0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

