
# Ivr

*This model accepts additional fields of type Object.*

## Structure

`Ivr`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `enabled_message` | `TrueClass \| FalseClass` | Optional | Flag to indicate if a valid IVR transaction was detected. |
| `encryption_key` | `String` | Optional | Encryption key to be used in the event the ACS requires encryption of the credential field.<br><br>**Constraints**: *Maximum Length*: `16` |
| `encryption_mandatory` | `TrueClass \| FalseClass` | Optional | Flag to indicate if the ACS requires the credential to be encrypted. |
| `encryption_type` | `String` | Optional | An indicator from the ACS to inform the type of encryption that should be used in the event the ACS requires encryption of the credential field.<br><br>**Constraints**: *Maximum Length*: `20` |
| `label` | `String` | Optional | An ACS Provided label that can be presented to the Consumer. Recommended use with an application.<br><br>**Constraints**: *Maximum Length*: `20` |
| `prompt` | `String` | Optional | An ACS provided string that can be presented to the Consumer. Recommended use with an application.<br><br>**Constraints**: *Maximum Length*: `80` |
| `status_message` | `String` | Optional | An ACS provided message that can provide additional information or details.<br><br>**Constraints**: *Maximum Length*: `80` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
ivr = Ivr.new(
  enabled_message: false,
  encryption_key: 'encryptionKey4',
  encryption_mandatory: false,
  encryption_type: 'encryptionType2',
  label: 'label8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

