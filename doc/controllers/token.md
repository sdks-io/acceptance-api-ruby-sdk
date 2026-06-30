# Token

Token resources can act on different token types such as Customers, Payment Instruments or Instrument Identifiers.

```ruby
token_api = client.token
```

## Class Name

`TokenApi`

## Methods

* [Post Token Payment Credentials](../../doc/controllers/token.md#post-token-payment-credentials)
* [Get Card Art Asset](../../doc/controllers/token.md#get-card-art-asset)


# Post Token Payment Credentials

|  |  |  |  
| --- | --- | --- |  
|**Token**<br>A Token can represent your tokenized Customer, Payment Instrument or Instrument Identifier information.|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|**Payment Credentials**<br>Contains payment information such as the network token, generated cryptogram for Visa & MasterCard or dynamic CVV for Amex in a JSON Web Encryption (JWE) response.<br>Your system can use this API to retrieve the Payment Credentials for an existing Customer, Payment Instrument or Instrument Identifier.

```ruby
def post_token_payment_credentials(token_id,
                                   body,
                                   profile_id: nil)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `token_id` | `String` | Template, Required | The Id of a token representing a Customer, Payment Instrument or Instrument Identifier.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `body` | [`PostPaymentCredentialsRequest`](../../doc/models/post-payment-credentials-request.md) | Body, Required | - |
| `profile_id` | `String` | Header, Optional | The Id of a profile containing user specific TMS configuration.<br><br>**Constraints**: *Minimum Length*: `36`, *Maximum Length*: `36` |

## Response Type

**201**: A base64 encoded JSON Web Encryption (JWE) response containing encrypted Payment Credentials.

Example:
{
"kid":"a0eb65d572e556fddb68eb3a4078555605f7b283",
"cty":"json",
"typ":"JWT",
"enc":"A256GCM",
"alg":"RSA-OAEP-256"
}
[Encrypted Instrument Identifier Payment Credentials]

The encrypted Payment Credentials will contain the network token and cryptogram or dynamic CVV.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type `Mixed`.

## Example Usage

```ruby
token_id = 'tokenId0'

body = PostPaymentCredentialsRequest.new

result = token_api.post_token_payment_credentials(
  token_id,
  body
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request: e.g. A required header value could be missing. | `APIException` |
| 403 | Forbidden: e.g. The profile might not have permission to perform the operation. | `APIException` |
| 404 | Token Not Found. The Id may not exist or was entered incorrectly. | `APIException` |
| 410 | Token Not Available. The token has been deleted. | `APIException` |
| 500 | Unexpected error. | `APIException` |


# Get Card Art Asset

Retrieves Card Art for a specific Instrument Identifier. The Card Art is a visual representation of the cardholder's payment card.
Card Art is only available if a Network Token is successfully provisioned.

```ruby
def get_card_art_asset(instrument_identifier_id,
                       token_provider,
                       asset_type)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `instrument_identifier_id` | `String` | Template, Required | The Id of an Instrument Identifier.<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `32` |
| `token_provider` | [`TokenProvider1`](../../doc/models/token-provider-1.md) | Template, Required | The token provider. |
| `asset_type` | [`AssetType1`](../../doc/models/asset-type-1.md) | Template, Required | The type of asset. |

## Response Type

**200**: Returns the Card Art Asset Content of a Network Token

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`GetCardArtAssetResponse`](../../doc/models/get-card-art-asset-response.md).

## Example Usage

```ruby
instrument_identifier_id = 'instrumentIdentifierId0'

token_provider = TokenProvider1::AMEX

asset_type = AssetType1::ISSUERLOGO

result = token_api.get_card_art_asset(
  instrument_identifier_id,
  token_provider,
  asset_type
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

