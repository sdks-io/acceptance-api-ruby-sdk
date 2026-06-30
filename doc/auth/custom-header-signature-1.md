
# Custom Header Signature



Documentation for accessing and setting credentials for Accept.

## Auth Credentials

| Name | Type | Description | Getter |
|  --- | --- | --- | --- |
| Accept | `String` | - | `accept` |



**Note:** Auth credentials can be set using `AcceptCredentials` object, passed in as named parameter `accept_credentials` in the client initialization.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```ruby
require 'visa_acceptance_merged_spec'
include VisaAcceptanceMergedSpec

client = Client.new(
  accept_credentials: AcceptCredentials.new(
    accept: 'Accept'
  )
)
```


