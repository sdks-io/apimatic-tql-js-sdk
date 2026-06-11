# Documents

Upload supporting documents such as Bills of Lading, rate confirmations, proof of delivery, and carrier invoices. Documents are automatically parsed and linked to the appropriate invoice.

```ts
const documentsApi = new DocumentsApi(client);
```

## Class Name

`DocumentsApi`

## Methods

* [Upload Document](../../doc/controllers/documents.md#upload-document)
* [Upload Document Base 64](../../doc/controllers/documents.md#upload-document-base-64)


# Upload Document

Upload a document via `multipart/form-data` and associate it with an invoice. The request contains two parts:

- **file** — the raw binary document content
- **metadata** — a JSON string containing the invoice ID,
  document type, optional file name, and key-value tags
  (e.g., `"shortage": "2"`, `"palletCount": "14"`)

**Supported document types** are listed in the `DocumentType` enum.

Accepted asynchronously — returns `202` with a document receipt. To upload multiple documents, make one request per document.

```ts
async uploadDocument(
  file: FileWrapper,
  metadata: DocumentUploadMetadata,
  requestOptions?: RequestOptions
): Promise<ApiResponse<DocumentUploadResponse>>
```

## Authentication

This endpoint requires [bearerAuth](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `file` | `FileWrapper` | Form, Required | The document file content. |
| `metadata` | [`DocumentUploadMetadata`](../../doc/models/document-upload-metadata.md) | Form (JSON-Encoded), Required | Metadata for the document upload, provided as the `metadata` part of the `multipart/form-data` request. Specifies the invoice linkage, document classification, and optional tags. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### bearerAuth

`Factoring.Write`

## Response Type

**202**: Document accepted for processing and extraction.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`DocumentUploadResponse`](../../doc/models/document-upload-response.md).

## Example Usage

```ts
const file = new FileWrapper(fs.createReadStream('dummy_file'));

const metadata: DocumentUploadMetadata = {
  invoiceNumber: 'invoiceNumber6',
  documentType: DocumentType.BillOfLading,
  fileName: 'BOL-LD-2026-00142.pdf',
  tags: {
    'shortage': '2',
    'palletCount': '14',
    'sealNumber': 'SN-00482'
  },
};

try {
  const response = await documentsApi.uploadDocument(
    file,
    metadata
  );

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
| 400 | Validation error — missing required fields or invalid document type. | [`ProblemDetailsError`](../../doc/models/problem-details-error.md) |


# Upload Document Base 64

Upload a document as a base64-encoded string in a JSON request body and associate it with an invoice. Use this endpoint when `multipart/form-data` is inconvenient (e.g., from environments that prefer pure JSON payloads).

**Supported document types** are listed in the `DocumentType` enum.

Accepted asynchronously — returns `202` with a document receipt. To upload multiple documents, make one request per document.

```ts
async uploadDocumentBase64(
  body: Base64DocumentUploadRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<DocumentUploadResponse>>
```

## Authentication

This endpoint requires [bearerAuth](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`Base64DocumentUploadRequest`](../../doc/models/base-64-document-upload-request.md) | Body, Required | A JSON payload containing the base64-encoded document content along with invoice linkage, document type, and optional tags. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### bearerAuth

`Factoring.Write`

## Response Type

**202**: Document accepted for processing and extraction.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`DocumentUploadResponse`](../../doc/models/document-upload-response.md).

## Example Usage

```ts
const body: Base64DocumentUploadRequest = {
  invoiceNumber: 'invoiceNumber6',
  documentType: DocumentType.BillOfLading,
  document: {
    content: 'JVBERi0xLjQKJcfs...',
    fileName: 'NOA-SwiftLogistics.pdf',
    contentType: 'application/pdf',
  },
  tags: {
    'shortage': '2',
    'palletCount': '14'
  },
};

try {
  const response = await documentsApi.uploadDocumentBase64(body);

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
| 400 | Validation error — missing required fields or invalid document type. | [`ProblemDetailsError`](../../doc/models/problem-details-error.md) |

