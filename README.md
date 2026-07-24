
# Getting Started with Freight Financials — Webhook Ingestion API

## Introduction

Receives real-time event callbacks from freight audit providers (currently [Navix](https://www.navix.io)) and publishes them to Kafka for downstream processing.

### Request Flow

```
Navix ──POST──▶ APIM ──validates key, stamps X-Tenant-Id──▶ Webhooks API ──publishes──▶ Kafka
```

1. **Navix** fires an HTTP callback when an event occurs (invoice created, dispute updated, etc.).
2. **Azure API Management (APIM)** authenticates the caller via subscription key or OAuth client credentials, then forwards the request with an `X-Tenant-Id` header identifying the tenant.
3. **This service** validates the tenant header, deserializes the Navix payload, maps it to a provider-agnostic domain event, and publishes it to a Kafka topic.
4. **Downstream consumers** (the Events function app) process the domain events asynchronously.

### Authentication

This API does **not** use Entra ID / OAuth for inbound requests. Authentication is handled at the APIM layer.

All requests must include the **`X-Tenant-Id`** header. Requests without this header receive a `401 Unauthorized` response.

When testing from Swagger UI, click the **Authorize** button and enter your tenant identifier in the `X-Tenant-Id` field.

## Install the Package

Run the following command from your project directory to install the package from npm:

```bash
npm install apimatic-tql-sdk@0.0.2
```

For additional package details, see the [Npm page for the apimatic-tql-sdk@0.0.2 npm](https://www.npmjs.com/package/apimatic-tql-sdk/v/0.0.2).

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/apimatic-tql-js-sdk/tree/0.0.2/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| timeout | `number` | Timeout for API calls.<br>*Default*: `30000` |
| httpClientOptions | [`Partial<HttpClientOptions>`](https://www.github.com/sdks-io/apimatic-tql-js-sdk/tree/0.0.2/doc/http-client-options.md) | Stable configurable http client options. |
| unstableHttpClientOptions | `any` | Unstable configurable http client options. |
| logging | [`PartialLoggingOptions`](https://www.github.com/sdks-io/apimatic-tql-js-sdk/tree/0.0.2/doc/partial-logging-options.md) | Logging Configuration to enable logging |

The API client can be initialized as follows:

### Code-Based Client Initialization

```ts
import { Client, LogLevel } from 'apimatic-tql-sdk';

const client = new Client({
  timeout: 30000,
  logging: {
    logLevel: LogLevel.Info,
    logRequest: {
      logBody: true
    },
    logResponse: {
      logHeaders: true
    }
  },
});
```

### Configuration-Based Client Initialization

```ts
import * as path from 'path';
import * as fs from 'fs';
import { Client } from 'apimatic-tql-sdk';

// Provide absolute path for the configuration file
const absolutePath = path.resolve('./config.json');

// Read the configuration file content
const fileContent = fs.readFileSync(absolutePath, 'utf-8');

// Initialize client from JSON configuration content
const client = Client.fromJsonConfig(fileContent);
```

See the [Configuration-Based Client Initialization](https://www.github.com/sdks-io/apimatic-tql-js-sdk/tree/0.0.2/doc/configuration-based-client-initialization.md) section for details.

### Environment-Based Client Initialization

```ts
import * as dotenv from 'dotenv';
import * as path from 'path';
import * as fs from 'fs';
import { Client } from 'apimatic-tql-sdk';

// Optional - Provide absolute path for the .env file
const absolutePath = path.resolve('./.env');

if (fs.existsSync(absolutePath)) {
  // Load environment variables from .env file
  dotenv.config({ path: absolutePath, override: true });
}

// Initialize client using environment variables
const client = Client.fromEnvironment(process.env);
```

See the [Environment-Based Client Initialization](https://www.github.com/sdks-io/apimatic-tql-js-sdk/tree/0.0.2/doc/environment-based-client-initialization.md) section for details.

## List of APIs

* [Assignments](https://www.github.com/sdks-io/apimatic-tql-js-sdk/tree/0.0.2/doc/controllers/assignments.md)
* [Documents](https://www.github.com/sdks-io/apimatic-tql-js-sdk/tree/0.0.2/doc/controllers/documents.md)
* [Freight Audit](https://www.github.com/sdks-io/apimatic-tql-js-sdk/tree/0.0.2/doc/controllers/freight-audit.md)
* [Invoices](https://www.github.com/sdks-io/apimatic-tql-js-sdk/tree/0.0.2/doc/controllers/invoices.md)
* [Loads](https://www.github.com/sdks-io/apimatic-tql-js-sdk/tree/0.0.2/doc/controllers/loads.md)
* [Rating](https://www.github.com/sdks-io/apimatic-tql-js-sdk/tree/0.0.2/doc/controllers/rating.md)

## SDK Infrastructure

### Configuration

* [HttpClientOptions](https://www.github.com/sdks-io/apimatic-tql-js-sdk/tree/0.0.2/doc/http-client-options.md)
* [RetryConfiguration](https://www.github.com/sdks-io/apimatic-tql-js-sdk/tree/0.0.2/doc/retry-configuration.md)
* [ProxySettings](https://www.github.com/sdks-io/apimatic-tql-js-sdk/tree/0.0.2/doc/proxy-settings.md)
* [Configuration-Based Client Initialization](https://www.github.com/sdks-io/apimatic-tql-js-sdk/tree/0.0.2/doc/configuration-based-client-initialization.md)
* [Environment-Based Client Initialization](https://www.github.com/sdks-io/apimatic-tql-js-sdk/tree/0.0.2/doc/environment-based-client-initialization.md)
* [PartialLoggingOptions](https://www.github.com/sdks-io/apimatic-tql-js-sdk/tree/0.0.2/doc/partial-logging-options.md)
* [PartialRequestLoggingOptions](https://www.github.com/sdks-io/apimatic-tql-js-sdk/tree/0.0.2/doc/partial-request-logging-options.md)
* [PartialResponseLoggingOptions](https://www.github.com/sdks-io/apimatic-tql-js-sdk/tree/0.0.2/doc/partial-response-logging-options.md)
* [LoggerInterface](https://www.github.com/sdks-io/apimatic-tql-js-sdk/tree/0.0.2/doc/logger-interface.md)

### HTTP

* [HttpRequest](https://www.github.com/sdks-io/apimatic-tql-js-sdk/tree/0.0.2/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/sdks-io/apimatic-tql-js-sdk/tree/0.0.2/doc/api-response.md)
* [ApiError](https://www.github.com/sdks-io/apimatic-tql-js-sdk/tree/0.0.2/doc/api-error.md)

