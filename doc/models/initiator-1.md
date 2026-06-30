
# Initiator 1

*This model accepts additional fields of type Object.*

## Structure

`Initiator1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `stored_credential_used` | `TrueClass \| FalseClass` | Optional | Indicates to an issuing bank whether a merchant-initiated transaction came from a card that was already stored on file.<br><br>Possible values:<br><br>- **true** means the merchant-initiated transaction came from a card that was already stored on file.<br>- **false**  means the merchant-initiated transaction came from a card that was not stored on file. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
initiator1 = Initiator1.new(
  stored_credential_used: false,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

