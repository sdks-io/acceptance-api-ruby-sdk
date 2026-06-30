
# Installment Information 10

*This model accepts additional fields of type Object.*

## Structure

`InstallmentInformation10`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `number_of_installments` | `String` | Optional | Number of Installments. |
| `identifier` | `String` | Optional | Standing Instruction/Installment identifier. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
installment_information10 = InstallmentInformation10.new(
  number_of_installments: 'numberOfInstallments4',
  identifier: 'identifier8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

