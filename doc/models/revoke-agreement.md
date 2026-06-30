
# Revoke Agreement

*This model accepts additional fields of type Object.*

## Structure

`RevokeAgreement`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `href` | `String` | Optional | This is the endpoint of the resource that was created by the successful request. |
| `method` | `String` | Optional | `method` refers to the HTTP method that you can send to the `self` endpoint to retrieve details of the resource. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
revoke_agreement = RevokeAgreement.new(
  href: 'href2',
  method: 'method6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

