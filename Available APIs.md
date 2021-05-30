# API Schemas

# Address
The APIs available to each `workspace` are available at `https://<workspace>.api.vitruvi.cc` having to have a valid user to view them.
For example: https://training.api.vitruvi.cc

# API schema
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
