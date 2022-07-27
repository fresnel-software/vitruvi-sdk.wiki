# Optimizing API Calls

It is highly recommended that calls to any APIs that retrieve multiple records, also make use of [paging](API%20Paging.md), [filtering](API%20Filtering.md) and [field selection](API%20Field%20Selection.md) to reduce the payload returned by Vitruvi for performance and minimizing system load. 

As a rule of thumb, API calls should complete and return the necessary data in no more than 1 to 3 seconds. If calls are taking longer than this, it is recommended that the paging, filtering and field selection be modified accordingly to reduce the result payloads. 

This document refers solely to the *_query* APIs and the *_Raw* APIs. Other APIs may or may not implement paging. For further information on those APIs, please refer to the Swagger OpenAPI documentation at `https://<workspace>.api.vitruvi.cc`.

Unlike [paging](API%20Paging.md) and [field selection](API%20Field%20Selection.md), [filtering](API%20Filtering.md) uses a different syntax for [*raw* APIs](API%20Filtering%20Raw%20APIs.md) vs [*_query* APIs](API%20Filtering%20Query%20APIs.md). 
