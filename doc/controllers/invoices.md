# Invoices

Submit, search, and query factoring company invoices. An invoice references a TQL load and includes carrier information, stop details, line-item charges, and reference numbers. Documents are submitted separately via the Documents endpoints.

```ts
const invoicesApi = new InvoicesApi(client);
```

## Class Name

`InvoicesApi`

## Methods

* [Submit Invoice](../../doc/controllers/invoices.md#submit-invoice)
* [Get Invoice Status](../../doc/controllers/invoices.md#get-invoice-status)
* [Search Invoices](../../doc/controllers/invoices.md#search-invoices)


# Submit Invoice

Submit a factoring company invoice against a TQL load. The request must include the TQL load number, the factoring company's invoice number, carrier details, at least two stops (origin and destination), one or more charges, and at least one reference number.

The invoice is accepted asynchronously — a `202 Accepted` response is returned immediately with the generated invoice ID. Use `GET /api/invoices/{invoiceNumber}` to poll for processing completion and to retrieve any exceptions.

```ts
async submitInvoice(
  body: SubmitInvoiceRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SubmitInvoiceResponse>>
```

## Authentication

This endpoint requires [bearerAuth](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SubmitInvoiceRequest`](../../doc/models/submit-invoice-request.md) | Body, Required | The factoring company invoice payload including TQL load number, factoring company invoice number, carrier information, stops, charges, reference numbers, and operational dates. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### bearerAuth

`Factoring.Write`

## Response Type

**202**: Invoice accepted for asynchronous processing. Returns the invoice number and a `receivedAt` timestamp.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SubmitInvoiceResponse`](../../doc/models/submit-invoice-response.md).

## Example Usage

```ts
const body: SubmitInvoiceRequest = {
  loadNumber: 'LD-2026-00142',
  invoiceNumber: 'FC-INV-2026-00987',
  carrier: {
    mcNumber: 'MC-654321',
    carrierName: 'Swift Logistics LLC',
    dotNumber: '7654321',
    scac: 'SWFT',
  },
  factoringCompany: {
    companyName: 'OTR Capital',
    email: 'billing@otrcapital.com',
    phone: '+1-770-999-0000',
  },
  stops: [
    {
      stopType: StopType.Pu,
      sequence: 1,
      location: {
        name: 'Acme Distribution Center',
        address: '4289 Ivy Lane',
        address2: 'Suite 200',
        city: 'Cincinnati',
        state: 'OH',
        postalCode: '45202',
        country: 'US',
      },
    }
  ],
  charges: [
    {
      chargeCode: {
        value: '420',
        description: 'Fuel Surcharge',
        origin: ChargeCodeOrigin.Sac,
      },
      amount: 250,
      itemId: 'ITEM-001',
      currency: 'USD',
      externalId: 'CHG-FUEL-001',
    }
  ],
  referenceNumbers: [
    {
      referenceType: ReferenceType.Pro,
      value: 'PRO-20260401-001',
    }
  ],
  invoiceDate: '2026-04-15',
  type: InvoiceType.Invoice,
  carrierInvoiceNumber: 'CARR-98765',
  invoiceDueDate: '2026-05-15',
  paymentTerms: 'Net30',
};

try {
  const response = await invoicesApi.submitInvoice(body);

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
    if (error instanceof ProblemDetailsError) {
      console.log(error.result);
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Validation error — the request body is missing required fields or contains invalid data. Review the `detail` field for specifics. | [`ProblemDetailsError`](../../doc/models/problem-details-error.md) |


# Get Invoice Status

Retrieve the current processing status of a previously submitted invoice. If processing is complete, the response indicates success. If there are outstanding exceptions (missing documents, charge discrepancies, data mismatches, etc.), they are listed in the `exceptions` array.

This endpoint also confirms whether data you submitted has been ingested — if `status` is `Received` or beyond, the data is in the system.

```ts
async getInvoiceStatus(
  invoiceNumber: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<InvoiceStatusResponse>>
```

## Authentication

This endpoint requires [bearerAuth](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceNumber` | `string` | Template, Required | The factoring company's invoice number (provided when submitting via `POST /api/invoices`). |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### bearerAuth

`Factoring.Read`

## Response Type

**200**: Invoice status retrieved successfully.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`InvoiceStatusResponse`](../../doc/models/invoice-status-response.md).

## Example Usage

```ts
const invoiceNumber = 'invoiceNumber0';

try {
  const response = await invoicesApi.getInvoiceStatus(invoiceNumber);

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
    if (error instanceof ProblemDetailsError) {
      console.log(error.result);
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Invoice not found — no invoice exists with the specified invoice number. | [`ProblemDetailsError`](../../doc/models/problem-details-error.md) |


# Search Invoices

Search for invoices using optional filter criteria. Returns a paginated list of invoice summaries including the invoice ID, a direct URI to retrieve full details, the factoring company invoice number, TQL load number, current status, and the last-updated timestamp.

**Scoping:** Results are automatically scoped to invoices submitted by the authenticated factoring company. You will only see invoices where *you* are the factor — you cannot query invoices submitted by other parties.

**Filter logic:** Filters use **AND** across different fields and **OR** within array-valued fields. For example, searching with `lastUpdatedAfter = 2026-04-03` **and** `statuses = [Approved, PendingExceptions]` returns invoices updated today that are in *either* `Approved` or `PendingExceptions` status.

This is a synchronous call — results are returned immediately.

```ts
async searchInvoices(
  body: InvoiceSearchRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<InvoiceSearchResponse>>
```

## Authentication

This endpoint requires [bearerAuth](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`InvoiceSearchRequest`](../../doc/models/invoice-search-request.md) | Body, Required | Search filters and pagination parameters. All filter fields are optional — omit a field to skip that filter. Provide at least `page` and `pageSize` for pagination. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### bearerAuth

`Factoring.Read`

## Response Type

**200**: Paginated list of matching invoices.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`InvoiceSearchResponse`](../../doc/models/invoice-search-response.md).

## Example Usage

```ts
const body: InvoiceSearchRequest = {
  page: 1,
  pageSize: 25,
  loadNumbers: [
    'LD-2026-00142',
    'LD-2026-00143'
  ],
  invoiceNumbers: [
    'FC-INV-2026-00987'
  ],
  statuses: [
    InvoiceStatus.Approved,
    InvoiceStatus.PendingExceptions
  ],
  carrierNames: [
    'Swift',
    'Werner'
  ],
  carrierDotNumbers: [
    '3736800',
    '7654321'
  ],
  carrierMcNumbers: [
    'MC-654321',
    'MC-123456'
  ],
  lastUpdatedAfter: '04/03/2026 00:00:00',
  lastUpdatedBefore: '04/04/2026 00:00:00',
  receivedAfter: '03/01/2026 00:00:00',
  receivedBefore: '04/01/2026 00:00:00',
};

try {
  const response = await invoicesApi.searchInvoices(body);

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
    if (error instanceof ProblemDetailsError) {
      console.log(error.result);
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Validation error — invalid filter criteria or pagination parameters. | [`ProblemDetailsError`](../../doc/models/problem-details-error.md) |

