
# Device Information

*This model accepts additional fields of type Object.*

## Structure

`DeviceInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | Value created by the client software that uniquely identifies the POS device.<br>Visa Acceptance does not forward this value to the processor. Instead, the value is forwarded to<br>the Visa Acceptance reporting functionality.<br><br>This field is supported only for authorizations and credits on these processors:<br><br>- American Express Direct<br>- Credit Mutuel-CIC<br>- FDC Nashville Global<br>- OmniPay Direct<br>- SIX<br><br>Optional field.<br>String (32) |
| `host_name` | `String` | Optional | DNS resolved hostname from `ipAddress`.<br><br>**Constraints**: *Maximum Length*: `60` |
| `ip_address` | `String` | Optional | IP address of the customer.<br><br>#### Used by<br><br>**Authorization, Capture, and Credit**<br>Optional field.<br><br>**Constraints**: *Maximum Length*: `45` |
| `user_agent` | `String` | Optional | Customer’s browser as identified from the HTTP header data. For example, `Mozilla` is the value that identifies<br>the Netscape browser.<br><br>**Constraints**: *Maximum Length*: `40` |
| `fingerprint_session_id` | `String` | Optional | Field that contains the session ID that you send to Decision Manager to obtain the device fingerprint<br>information. The string can contain uppercase and lowercase letters, digits, hyphen (-), and<br>underscore (_). However, do not use the same uppercase and lowercase letters to indicate<br>different session IDs.<br><br>The session ID must be unique for each merchant ID. You can use any string that you are already<br>generating, such as an order number or web session ID.<br><br>The session ID must be unique for each page load, regardless of an individual’s web session ID.<br>If a user navigates to a profiled page and is assigned a web session, navigates away from the<br>profiled page, then navigates back to the profiled page, the generated session ID should be different<br>and unique. You may use a web session ID, but it is preferable to use an application GUID (Globally<br>Unique Identifier). This measure ensures that a unique ID is generated every time the page is<br>loaded, even if it is the same user reloading the page. |
| `use_raw_fingerprint_session_id` | `TrueClass \| FalseClass` | Optional, Read-only | Boolean that indicates whether request contains the device fingerprint information.<br>Values:<br><br>- `true`: Use raw fingerprintSessionId when looking up device details.<br>- `false` (default): Use merchant id + fingerprintSessionId as the session id for Device detail collection. |
| `device_type` | `String` | Optional | The device type at the client side.<br><br>**Constraints**: *Maximum Length*: `60` |
| `app_url` | `String` | Optional | This field will contain the deep link that would help the Customer App to wake up. |
| `metadata` | `String` | Optional | Verifies that the payment is originating from a valid, user-approved application and device. Sending this field helps reduce fraud and declined transactions.<br>Note The length is set for a hexadecimal representation of the GUID/UUID. This field accepts a 36-character string (with hyphens) or a 32-character string (without hyphens).<br>Example 123e4567-e89b-12d3-a456-426655440000<br>Example 123e4567e89b12d3a456426655440000<br><br>**Constraints**: *Maximum Length*: `36` |
| `raw_data` | [`Array[RawDatum]`](../../doc/models/raw-datum.md) | Optional | - |
| `http_accept_browser_value` | `String` | Optional | Value of the Accept header sent by the customer’s web browser.<br>**Note** If the customer’s browser provides a value, you must include it in your request.<br><br>**Constraints**: *Maximum Length*: `255` |
| `http_accept_content` | `String` | Optional | The exact content of the HTTP accept header.<br><br>**Constraints**: *Maximum Length*: `256` |
| `http_browser_email` | `String` | Optional | Email address set in the customer’s browser, which may differ from customer email. |
| `http_browser_language` | `String` | Optional | Value represents the browser language as defined in IETF BCP47.<br>Example:en-US, refer   for more details.<br><br>**Constraints**: *Maximum Length*: `8` |
| `http_browser_java_enabled` | `TrueClass \| FalseClass` | Optional | A Boolean value that represents the ability of the cardholder browser to execute Java.<br>Value is returned from the navigator.javaEnabled property. Possible Values:True/False |
| `http_browser_java_script_enabled` | `TrueClass \| FalseClass` | Optional | A Boolean value that represents the ability of the cardholder browser to execute JavaScript. Possible Values:True/False.<br>**Note**: Merchants should be able to know the values from fingerprint details of cardholder's browser. |
| `http_browser_color_depth` | `String` | Optional | Value represents the bit depth of the color palette for displaying images, in bits per pixel.<br>Example : 24, refer  for more details<br><br>**Constraints**: *Maximum Length*: `2` |
| `http_browser_screen_height` | `String` | Optional | Total height of the Cardholder's scree in pixels, example: 864.<br><br>**Constraints**: *Maximum Length*: `6` |
| `http_browser_screen_width` | `String` | Optional | Total width of the cardholder's screen in pixels. Example: 1536.<br><br>**Constraints**: *Maximum Length*: `6` |
| `http_browser_time_difference` | `String` | Optional | Time difference between UTC time and the cardholder browser local time, in minutes, Example:300<br><br>**Constraints**: *Maximum Length*: `5` |
| `user_agent_browser_value` | `String` | Optional | Value of the User-Agent header sent by the customer’s web browser.<br>Note If the customer’s browser provides a value, you must include it in your request.<br><br>**Constraints**: *Maximum Length*: `255` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
device_information = DeviceInformation.new(
  id: 'id0',
  host_name: 'hostName4',
  ip_address: 'ipAddress0',
  user_agent: 'userAgent6',
  fingerprint_session_id: 'fingerprintSessionId8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

