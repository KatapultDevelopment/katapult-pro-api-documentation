# Katapult Pro API Documentation

Welcome to the Katapult Pro API!

## Versions
- **[Katapult Pro API v3](v3/README.md) — current, recommended for new integrations**
- [Katapult Pro API v2](v2/DocumentationV2.MD) — deprecated effective January 1, 2027. Existing integrations can continue to use v2, but should migrate to v3.
- [Katapult Pro API v1 documentation](https://documenter.getpostman.com/view/9081167/SVtVV93W) — v1 will no longer be available after December 31, 2026, at 11:59 PM EST.

New integrations should use **v3**. For help migrating from v1 or v2, see the
[v3 getting-started guide](v3/guides/getting-started.md).

**v3 lets you read and update individual nodes, connections, and sections without
fetching or rewriting the entire job.** It also adds access to photo elements,
calibration anchors, traces, models, and users, along with consistent success
and error responses and a machine-readable [OpenAPI spec](v3/openapi.yaml).
For token costs and limits, see [Rate Limits & Tokens](v3/rate-limits.md).

## Introduction

[API](https://en.wikipedia.org/wiki/API) stands for Application Programming Interface: a software intermediary that allows a user to programmatically access application resources without using a front end interface. They are useful for automating tasks, integrating with other applications, and building custom solutions. Katapult Pro has an API that allows users to programmatically access and manipulate their Katapult Pro data, including jobs, users, company information, and more.

The Katapult Pro API is a [RESTful](https://en.wikipedia.org/wiki/REST) API that uses standard HTTP methods (GET, POST, DELETE) to interact with resources.

## Getting Started

### Authentication

To get started with the Katapult Pro API, you will need to obtain an API key. This key is used to authenticate your requests and ensure that only authorized users can access your data. For v2 and v3, see the [API Key generation guide](v2/DocumentationV2.MD#api-key-generation).

### Usage

Once you have your API key, you can start making requests to the Katapult Pro API. Use the v3 base URL for new integrations:
```sh
https://katapultpro.com/api/v3
```

Existing v2 integrations use `https://katapultpro.com/api/v2`.

Private server users should use their private server domain instead of katapultpro.com.

To interact with the API, send HTTP requests to the appropriate endpoint (see respective API documentation for details on endpoints). The API will respond with JSON data, which you can parse and use in your application. To get started making request, you can use a command line tool like [cURL](https://curl.se/).

Programming languages like Python, JavaScript, and Ruby have methods and libraries for making HTTP requests and parsing JSON data. Here are some recommendations and resources for popular programming languages (be sure to check the documentation for your specific version of the language and determine the appropriateness of the library for your use case):

| Language | Making Requests | Parsing Responses |
| --- | --- | --- |
| bash | [cURL](https://curl.se/) | [jq](https://stedolan.github.io/jq/) |
| Python | [requests](https://docs.python-requests.org/en/latest/) | [json](https://docs.python.org/3/library/json.html) |
| JavaScript | [fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) | [JSON.parse()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse) |
| Ruby | [Net::HTTP](https://ruby-doc.org/stdlib-2.7.0/libdoc/net/http/rdoc/Net/HTTP.html) | [JSON.parse](https://ruby-doc.org/stdlib-2.7.0/libdoc/json/rdoc/JSON.html#method-c-parse) |
| Java | [HttpURLConnection](https://docs.oracle.com/javase/7/docs/api/java/net/HttpURLConnection.html) | [Jackson](https://github.com/FasterXML/jackson-databind/) |

### Request Endpoints and Responses

Endpoints in a RESTful API are the URLs that you send requests to. Each endpoint corresponds to a specific resource or action in the API. Refer to the respective API documentation for a list of available endpoints and their descriptions.

Responses from the API will be in JSON format and contain information about how the request was processed, most importantly with any requested data, and whether it was successful or not. The response will also include an HTTP status code that indicates the success or failure of the request.

| HTTP Status Code | Description |
| --- | --- |
| 200 | OK - The request was successful and the response contains the requested data. |
| 400 | Bad Request - The request was invalid or malformed. |
| 401 | Unauthorized - The request did not include a valid API key or the API key is invalid. |
| 404 | Not Found - The requested resource was not found. |
| 429 | Too Many Requests - Inspect the error type. In v2/v3, `server_busy` includes a `Retry-After` interval; `company_monthly_token_limit_exceeded` means stop until the monthly limit resets. Per-minute token-bucket depletion is currently advisory. |
| 500 | Internal Server Error - An error occurred on the server while processing the request. |

### Getting IDs from Katapult Pro

Unlike with the Katapult Pro web application, the API primarily identifies resources by their IDs. Particularly when getting started with the API, it is helpful to work with data that is already accessible in Katapult Pro, and you can get the IDs of common resources from the Katapult Pro web application from the URL of certain pages. The following examples show how to get IDs from Desktop (/map).

| Resource | URL Example | Notes |
| --- | --- | --- |
| Job | https://katapultpro.com/map/#-MWjCEDgYy9qzw2zZ2dc | `-MWjCEDgYy9qzw2zZ2dc` is the job ID. Selecting a job from the job chooser will put this in the URL. |
| Node | https://katapultpro.com/map/#-MWjCEDgYy9qzw2zZ2dc/n-MTLZaZZiv_iMOEKc70T | `-MTLZaZZiv_iMOEKc70T` is the node ID. Selecting a node on the map will put this in the URL. Be sure to _not_ include the `n` prefix. |
| Connection | https://katapultpro.com/map/#-MWjCEDgYy9qzw2zZ2dc/c-MJ93SdtSMBWcCWdRBFN | `-MJ93SdtSMBWcCWdRBFN` is the connection ID. Selecting a connection on the map will put this in the URL. Be sure to _not_ include the `c` prefix. |
| Section | https://katapultpro.com/map/#-MWjCEDgYy9qzw2zZ2dc/s-MJ93SdtSMBWcCWdRBFN:midpoint_section | `midpoint_section` is the section ID. Selecting a section on the map will put this in the URL. Note that the section ID is the last part of the URL after the `:`. |
