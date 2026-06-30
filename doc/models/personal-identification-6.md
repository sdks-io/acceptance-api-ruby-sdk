
# Personal Identification 6

*This model accepts additional fields of type Object.*

## Structure

`PersonalIdentification6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `String` | Optional | The type of the identification.<br><br>Possible values:<br><br>- `NATIONAL`<br>- `CPF`<br>- `CPNJ`<br>- `CURP`<br>- `SSN`<br>- `DRIVER_LICENSE`<br>- `PASSPORT_NUMBER`<br>- `PERSONAL_ID`<br>- `TAX_ID`<br>- `BR_CPF`     The individual tax ID type, typically is 11 characters long<br>- `BR_CNPJ`    The business tax ID type, typically is 14 characters long.<br><br>This field is supported only on the following processors.<br><br>#### ComercioLatino<br><br>Set this field to the Cadastro de Pessoas Fisicas (CPF).<br><br>#### Visa Acceptance Latin American Processing<br><br>Supported for Redecard in Brazil. Set this field to the Cadastro de Pessoas Fisicas (CPF), which is required for AVS for Redecard in Brazil.<br>**Note** Visa Acceptance Latin American Processing is the name of a specific processing connection that Visa Acceptance supports. In the Visa Acceptance API documentation, Visa Acceptance Latin American Processing does not refer to the general topic of processing in Latin America. The information in this field description is for the specific processing connection called Visa Acceptance Latin American Processing. It is not for any other Latin American processors that Visa Acceptance supports. |
| `id` | `String` | Optional | The value of the identification type. This field is supported only on the following processors.<br><br>#### ComercioLatino<br><br>Set this field to the Cadastro de Pessoas Fisicas (CPF).<br><br>#### Visa Acceptance Latin American Processing<br><br>Supported for Redecard in Brazil. Set this field to the Cadastro de Pessoas Fisicas (CPF), which is required for AVS for Redecard in Brazil.<br>**Note** Visa Acceptance Latin American Processing is the name of a specific processing connection that Visa Acceptance supports. In the Visa Acceptance API documentation, Visa Acceptance Latin American Processing does not refer to the general topic of processing in Latin America. The information in this field description is for the specific processing connection called Visa Acceptance Latin American Processing. It is not for any other Latin American processors that Visa Acceptance supports.  <br>If `type = PASSPORT`, this is the cardholder's passport number.<br>Recommended for Discover ProtectBuy.<br><br>**Constraints**: *Maximum Length*: `26` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
personal_identification6 = PersonalIdentification6.new(
  type: 'type2',
  id: 'id8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

