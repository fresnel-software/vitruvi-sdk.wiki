
Vitruvi has a built-in scripting engine that is very powerful for automating workflows  within Vitruvi.

**_The scripting engine in Vitruvi uses Python and runs directly against the underlying data models in Vitruvi. This makes it a very fast and powerful way to build complex logic, however poorly written scripts can introduce proformance issues and data corruption. Consequently, the work to write these scripts is not open to the wider user community. All scripts must be written and maintained by Vitruvi Professional Services and are peer reviewed before being implemented._**

This page is intended to provide an understanding of the capability of Vitruvi scripts and what types of tasks are typically done with each type of script.







Vitruvi uses a RESTful API to interact with its services. It uses standard HTTP requests and responses with JSON objects.

## Making Requests
Vitruvi uses simple HTTP requests with RESTful verbs (GET, POST, DELETE) to send and retrieve data. Authentication and authorization for requests is handled via basic HTTP authentication, JWT tokens (recommended) or access tokens.

GET or DELETE requests will usually include the identifier as part of the URL address. For example, retrieving information for a specific Work Item:
`/api/v1/wbs/work_items/{id}/`

Optional parameters will usually use a querystring key/value parameter after the URL. For example, getting the first 50 Work Items of a specific Work Order (Id=135 in this case):
`/api/v1/wbs/work_items/?limit=50&offset=0&work_order=135`

All POST requests should use the header Content-type: application/json along with any required data using a raw JSON-formatted body. POST requests do not generally accept form style key-value requests.

Failures will normally respond with a non-200 error code, usually 400 for errors in the request, or 500 for internal issues.

__Note that 500 errors are most commonly a result of bad syntax in the [filter criteria](Filtering.md) or in the [field selection](Field_selection.md) query parameters. 

It's highly recommended that each GET request should include the [`limit`](Paging.md) parameter. The response will contain the paginated results, and how to obtain the next/previous page.
