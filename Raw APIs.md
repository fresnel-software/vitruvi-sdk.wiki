# Raw APIs

For applications where performance is of high importance, Vitruvi publishes a set of **raw** APIs that return the data for each data model directly without calculations, manipulations or full user level security.

**Please note however that as these APIs are designed for performance and return data from the data model in its source form, the APIs are only accessible using [[access tokens|Auth.md]] assigned to an account with `superuser` or `service` level permissions and can therefore see all data.**

These APIs are in the form 

`/api/v1/raw/{app_name}/{model_name}`

The following are the most common app_name/model_name combinations used: 

| App Name | Model Name | Comments |
| --- | --- | --- |


