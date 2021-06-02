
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

# _Query APIs

Query APIs in this context are any API endpoints that are suffixed with `_query`. These APIs differ from other APIs in that they offer pre-joined, and pre-normalized (flattened) results without the need to make multiple API calls to be joined and transformed in another system.

Query APIs are useful when trying to get results around a particular entity type such as `Design Elements` or `Work Items`. 

As they are pre-joined they offer a very simply way of getting all the information related to those items, however this comes with the cost of an increased payload. 

When using these queries, pay particular attention to the [[page size||APIs/Paging.md]] and [[field selection|APIs/Field_selection.md]] in order to control the total payload to improve performance.

Some examples of the query endpoints are

`/api/v1/wbs/work_items_query`

`/api/v1/engineering/design_elements_query`

# Raw APIs

For applications where performance is of high importance, Vitruvi publishes a set of **raw** APIs that return the data for each data model directly without calculations, manipulations or full user level security.

**Please note however that as these APIs are designed for performance and return data from the data model in its source form, the APIs are only accessible using [[access tokens|Auth.md]] assigned to an account with `superuser` or `service` level permissions and can therefore see all data.**

These APIs are in the form 

`/api/v1/raw/{app_name}/{model_name}`

The following are the most common app_name/model_name combinations used: 

| App Name | Model Name | Comments |
| --- | --- | --- |
| contenttypes | ContentType |  |
| core | Account |  |
| core | CustomFieldSettings |  |
| core | CustomFieldValue |  |
| core | Comment |  |
| core | EntityFileFolder |  |
| core | EntityFile |  |
| core | WorkOrderCategory |  |
| core | WorkOrderCategoryPermissionSet |  |
| core | WorkItemCategory |  |
| core | PayableItemCategory |  |
| core | MaterialCategory |  |
| core | InfrastructureCategory |  |
| core | PremiseCategory |  |
| core | CrewCategory |  |
| core | EquipmentCategory |  |
| core | DesignElementCategory |  |
| core | CustomFieldCategory |  |
| core | UnitDimension |  |
| core | Unit |  |
| core | QuantityDescription |  |
| core | Company |  |
| core | CompanyDomain |  |
| core | Profile |  |
| core | UserTierChange |  |
| core | GpsLocation |  |
| core | Qualification |  |
| core | Role |  |
| core | Crew |  |
| core | CrewPersonRole |  |
| core | Equipment |  |
| core | Material |  |
| network_operator | Program |  |
| network_operator | ProgramStandard |  |
| network_operator | ProgramSegment |  |
| network_operator | PayableItemCategory |  |
| network_operator | MaterialCategory |  |
| network_operator | Material |  |
| network_operator | LaborItem |  |
| network_operator | InfrastructureCategory |  |
| network_operator | PremiseCategory |  |
| network_operator | WorkOrderCategory |  |
| network_operator | RegionLevel |  |
| network_operator | Region |  |
| network_operator | Premise |  |
| network_operator | ElementCategory |  |
| engineering | Process |  |
| engineering | ProcessSettingsTemplate |  |
| engineering | Design |  |
| engineering | DesignElement |  |
| engineering | DesignElementLink |  |
| engineering | DesignElementPhoto |  |
| engineering | Address |  |
| engineering | DesignElementMarkup |  |
| engineering | RedlineVertex |  |
| engineering | Offset |  |
| scheduling | ScheduleItemDependency |  |
| scheduling | Task |  |
| scheduling | TaskDependency |  |
| scheduling | TaskTemplate |  |
| scheduling | TaskTemplateDependency |  |
| invoicing | Invoice |  |
| invoicing | InvoiceItem |  |
| invoicing | PayableItem |  |
| invoicing | LaborMaterialPayableItem |  |
| invoicing | DeliverablePayableItem |  |
| invoicing | ProgressPayableItem |  |
| invoicing | TimesheetPayableItem |  |
| invoicing | PayableItemTemplate |  |
| invoicing | LaborMaterialPayableItemTemplate |  |
| invoicing | DeliverablePayableItemTemplate |  |
| invoicing | SubcontractPayableItemTemplate |  |
| invoicing | PricingLevelSet |  |
| invoicing | PricingLevel |  |
| invoicing | PricingRuleSet |  |
| invoicing | PricingRule |  |
| invoicing | DatePricingCondition |  |
| invoicing | RegionPricingCondition |  |
| invoicing | ProgramSegmentPricingCondition |  |
| invoicing | PurchaseOrder |  |
| invoicing | TaxCode |  |
| invoicing | TaxType |  |
| invoicing | TaxReference |  |
| invoicing | RegionTaxCode |  |
| production | ProductionReport |  |
| production | ProductionReportMultiStepApprover |  |
| production | ProductionReportLine |  |
| production | ProductionReportLocation |  |
| production | ProductionReportPicture |  |
| production | ProductionReportQuantity |  |
| production | ProductionReportCustomFieldVisibility |  |
| production | ExtraWorkOrderRequest |  |
| production | ExtraWorkItemRequest |  |
| production | ExtraWorkItemQuantityRequest |  |
| production | ReportDesignElementMarkup |  |
| production | ReportDesignElementMarkupItem |  |
| wbs | WorkPackageTemplate |  |
| wbs | LibraryWorkPackageTemplate |  |
| wbs | WorkPackage |  |
| wbs | WorkPackageFile |  |
| wbs | WorkOrderTemplateApproverLevel |  |
| wbs | LibraryWorkOrderTemplateApproverLevel |  |
| wbs | WorkOrderTemplate |  |
| wbs | LibraryWorkOrderTemplate |  |
| wbs | WorkOrder |  |
| wbs | WorkItemTemplate |  |
| wbs | LibraryWorkItemTemplate |  |
| wbs | WorkItem |  |
| wbs | WorkItemPhoto |  |
| wbs | WorkItemQuantityTemplate |  |
| wbs | LibraryWorkItemQuantityTemplate |  |
| wbs | WorkItemQuantity |  |
| wbs | MaterialRequirements |  |
| wbs | ElementWorkTemplate |  |
| wbs | LibraryElementWorkTemplate |  |
| wbs | ElementWorkQuantityTemplate |  |
| wbs | LibraryElementWorkQuantityTemplate |  |
| wbs | Subcontract |  |
| time_keeping | Timesheet |  |
| time_keeping | TimesheetMultiStepApprover |  |
| time_keeping | TimesheetAcknowledgment |  |
| time_keeping | Shift |  |
| time_keeping | Break |  |
| time_keeping | TimesheetLine |  |
| time_keeping | TimesheetCustomFieldVisibility |  |
| ticketing | Ticket |  |
| ticketing | TicketComment |  |
| ticketing | TicketAttachment |  |
| ticketing | TicketAction |  |
| ticketing | TicketActionChange |  |
| ticketing | TicketCollection |  |
| safety | SafetyWorkProcedureRequirement |  |
| safety | SafetyWorkProcedureRequirementFile |  |
| safety | SafetyWorkProcedure |  |
| safety | Hazard |  |
| safety | FieldLevelHazardAssessment |  |
| safety | FieldLevelHazardAssessmentSignature |  |
| safety | SafetyWorkProcedureAssessment |  |
| safety | FieldLevelSafetyWorkProcedure |  |
| safety | FieldLevelHazard |  |



