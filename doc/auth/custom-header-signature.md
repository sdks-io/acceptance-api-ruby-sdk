
# Custom Header Signature



Documentation for accessing and setting credentials for BearerAuth.

## Auth Credentials

| Name | Type | Description | Getter |
|  --- | --- | --- | --- |
| authorization | `String` | Enter your bearer token in the format **Bearer &lt;token&gt;** | `authorization` |



**Note:** Auth credentials can be set using `BearerAuthCredentials` object, passed in as named parameter `bearer_auth_credentials` in the client initialization.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```ruby
require 'visa_acceptance_merged_spec'
include VisaAcceptanceMergedSpec

client = Client.new(
  bearer_auth_credentials: BearerAuthCredentials.new(
    authorization: 'authorization'
  )
)
```


