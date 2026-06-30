
# Instrument Identifier 1

*This model accepts additional fields of type Object.*

## Structure

`InstrumentIdentifier1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `href` | `String` | Optional | This is the endpoint of the resource that was created by the successful request. |
| `method` | `String` | Optional | `method` refers to the HTTP method that you can send to the `self` endpoint to retrieve details of the resource. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
instrument_identifier1 = InstrumentIdentifier1.new(
  href: 'href6',
  method: 'method2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

