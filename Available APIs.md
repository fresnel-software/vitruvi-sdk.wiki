
# API schema

The APIs available to each `workspace` are available at `https://<<workspace>>.api.vitruvi.cc` having to have a valid user to view them.
For example: https://training.api.vitruvi.cc

Vitruvi publishes an OpenAPI schema of the available APIs on each `workspace`, with the parameters and verbs available at the root of the API url.

Although it is password protected (user of the workspace is needed), an example schema is published at:

https://raw.githubusercontent.com/fresnel-software/vitruvi-sdk/master/schema.json

For the best user experience, please log in into your `workspace` URL, but you can also view the current schema in:
https://editor.swagger.io/ and open the current schema (File -> Import URL -> paste 

`https://raw.githubusercontent.com/fresnel-software/vitruvi-sdk/master/schema.json`).

# Jobs
Some APIs allow to do batch/async processing. For example: 

POST to 
`/api/v1/wbs/work_items/batch/`

This APIs will return a job id, that then is used to get the status and response once completed:

`/api/v1/core/job_status/{job id}/`

# _Query APIs

Query APIs in this context are any API endpoints that are suffixed with `_query`. These APIs differ from other APIs in that they offer pre-joined, and pre-normalized (flattened) results without the need to make multiple API calls to be joined and transformed in another system.

Query APIs are useful when trying to get results around a particular entity type such as `Design Elements` or `Work Items`. 

As they are pre-joined they offer a very simply way of getting all the information related to those items, however this comes with the cost of an increased payload. 

When using these queries, pay particular attention to the [page size](API%20Paging) and [field selection](API%20Field%20Selection) in order to control the total payload to improve performance.

Some examples of the query endpoints are

### Engineering
`/api/v1/engineering/design_elements_query`
`/api/v1/engineering/design_elements_work_items_query`
`/api/v1/engineering/limited_design_elements_query`

### WBS
`/api/v1/wbs/work_packages_query`
`/api/v1/wbs/work_orders_query`
`​/api​/v1​/wbs​/work_items_query`
`/api/v1/wbs/work_item_quantities_query`

### Production
`/api/v1/production/production_reports_query`
`/api/v1/production/production_report_grid_query`

### Timesheets
`/api/v1/time_keeping/timesheets_query`
`/api/v1/time_keeping/timesheet_lines_query`

### Invoicing
`/api/v1/invoicing/invoice_items_query`
`/api/v1/invoicing/invoices_query`

### Ticketing
`/api/v1/ticketing/tickets_query`



# Raw APIs

For applications where performance is of high importance, Vitruvi publishes a set of **raw** APIs that return the data for each data model directly without calculations, manipulations or full user level security.

**Please note however that as these APIs are designed for performance and return data from the data model in its source form, the APIs are only accessible using [[access tokens|Auth.md]] assigned to an account with `superuser` or `service` level permissions and can therefore see all data.**

These APIs are in the form 

`/api/v1/raw/{app_name}/{model_name}`

For a list of the `app_name`'s and `model_name`'s, see [Raw API Models](Raw%20API%20Models.md).

# Other APIs

The typical API integration is for reporting pusposes, and in these cases it is rarely unnecessary to use any APIs outside of the raw or _query APIs. 

However, sometimes clients are looking to also push data into Vitruvi from other sources. In these cases, the remaining APIs not discussed above will need to be used.

The documentation for these APIs can be found in the Swagger OpenAPI documentation at `https://<<workspace>>.api.vitruvi.cc` .

