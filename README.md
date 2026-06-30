
# Getting Started with Visa Acceptance Merged Spec

## Introduction

All Visa Acceptance API specs merged together. These are available at https://developer.visaacceptance.com/api/reference/api-reference.html

## Install the Package

Install the gem from the command line:

```bash
gem install acceptance-api-sdk -v 0.0.1
```

Or add the gem to your Gemfile and run `bundle`:

```ruby
gem 'acceptance-api-sdk', '0.0.1'
```

For additional gem details, see the [RubyGems page for the acceptance-api-sdk gem](https://rubygems.org/gems/acceptance-api-sdk/versions/0.0.1).

## IRB Console Usage

You can explore the SDK interactively using IRB in two ways

### 1. Use IRB with Installed Gem

Open your system terminal (Command Prompt, Git Bash or macOS Terminal) and type the following command to start the irb console.

```bash
irb
```

Now you can load the SDK in the IRB

```ruby
require 'visa_acceptance_merged_spec'
include VisaAcceptanceMergedSpec
```

### 2. Use IRB within SDK

Open your system terminal (Command Prompt, Git Bash or macOS Terminal) and navigate to the root folder of SDK.

```
cd path/to/visa_acceptance_merged_spec
```

Now you can start the preconfigured irb console by running the following command

```bash
ruby bin/console
```

**_Note:_** This automatically loads the SDK from lib/

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| connection | `Faraday::Connection` | The Faraday connection object passed by the SDK user for making requests |
| adapter | `Faraday::Adapter` | The Faraday adapter object passed by the SDK user for performing http requests |
| timeout | `Float` | The value to use for connection timeout. <br> **Default: 60** |
| max_retries | `Integer` | The number of times to retry an endpoint call if it fails. <br> **Default: 0** |
| retry_interval | `Float` | Pause in seconds between retries. <br> **Default: 1** |
| backoff_factor | `Float` | The amount to multiply each successive retry's interval amount by in order to provide backoff. <br> **Default: 2** |
| retry_statuses | `Array` | A list of HTTP statuses to retry. <br> **Default: [408, 413, 429, 500, 502, 503, 504, 521, 522, 524]** |
| retry_methods | `Array` | A list of HTTP methods to retry. <br> **Default: %i[get put]** |
| http_callback | `HttpCallBack` | The Http CallBack allows defining callables for pre and post API calls. |
| proxy_settings | [`ProxySettings`](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/proxy-settings.md) | Optional proxy configuration to route HTTP requests through a proxy server. |
| logging_configuration | [`LoggingConfiguration`](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/logging-configuration.md) | The SDK logging configuration for API calls |
| bearer_auth_credentials | [`BearerAuthCredentials`](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/auth/custom-header-signature.md) | The credential object for Custom Header Signature |
| accept_credentials | [`AcceptCredentials`](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/auth/custom-header-signature-1.md) | The credential object for Custom Header Signature |

The API client can be initialized as follows:

### Code-Based Client Initialization

```ruby
require 'visa_acceptance_merged_spec'
include VisaAcceptanceMergedSpec

client = Client.new(
  bearer_auth_credentials: BearerAuthCredentials.new(
    authorization: 'authorization'
  ),
  accept_credentials: AcceptCredentials.new(
    accept: 'Accept'
  ),
  logging_configuration: LoggingConfiguration.new(
    log_level: Logger::INFO,
    request_logging_config: RequestLoggingConfiguration.new(
      log_body: true
    ),
    response_logging_config: ResponseLoggingConfiguration.new(
      log_headers: true
    )
  )
)
```

### Environment-Based Client Initialization

```ruby
require 'visa_acceptance_merged_spec'
include VisaAcceptanceMergedSpec

# Create client from environment
client = Client.from_env
```

See the [`Environment-Based Client Initialization`](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/environment-based-client-initialization.md) section for details.

## Authorization

This API uses the following authentication schemes.

* [`BearerAuth (Custom Header Signature)`](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/auth/custom-header-signature.md)
* [`Accept (Custom Header Signature)`](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/auth/custom-header-signature-1.md)

## List of APIs

* [Customer Shipping Address](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/controllers/customer-shipping-address.md)
* [Customer Payment Instrument](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/controllers/customer-payment-instrument.md)
* [Payment Instrument](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/controllers/payment-instrument.md)
* [Instrument Identifier](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/controllers/instrument-identifier.md)
* [Unified Checkout Capture Context](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/controllers/unified-checkout-capture-context.md)
* [Transient Token Data](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/controllers/transient-token-data.md)
* [Tokenized Card](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/controllers/tokenized-card.md)
* [Payments](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/controllers/payments.md)
* [Capture](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/controllers/capture.md)
* [Reversal](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/controllers/reversal.md)
* [Refund](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/controllers/refund.md)
* [Credit](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/controllers/credit.md)
* [Void](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/controllers/void.md)
* [Transaction Batches](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/controllers/transaction-batches.md)
* [Billing Agreements](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/controllers/billing-agreements.md)
* [Orders](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/controllers/orders.md)
* [Payment-Tokens](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/controllers/payment-tokens.md)
* [Customer](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/controllers/customer.md)
* [Token](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/controllers/token.md)
* [Transaction Details](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/controllers/transaction-details.md)

## SDK Infrastructure

### Configuration

* [ProxySettings](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/proxy-settings.md)
* [Environment-Based Client Initialization](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/environment-based-client-initialization.md)
* [AbstractLogger](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/abstract-logger.md)
* [LoggingConfiguration](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/logging-configuration.md)
* [RequestLoggingConfiguration](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/request-logging-configuration.md)
* [ResponseLoggingConfiguration](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/response-logging-configuration.md)

### HTTP

* [HttpResponse](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/http-response.md)
* [HttpRequest](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/api-response.md)
* [ApiHelper](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/api-helper.md)
* [DateTimeHelper](https://www.github.com/sdks-io/acceptance-api-ruby-sdk/tree/0.0.1/doc/date-time-helper.md)

