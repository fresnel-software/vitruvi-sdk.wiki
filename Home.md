# Vitruvi Integration

Vitruvi data integration is provided through an open but secured set of RESTful web APIs. These APIs can be used for many purposes but are primarily used for ETL tools, integrating with ERP systems and for reporting through tools such as Power Query for Excel, Power BI.

This document is split into separate sections to assist Vitruvi with the most common user cases. 

**The intention of this document is not to be a complete resouce for the underlying technologies, but rather to highlight specific common use cases for interacting with Vitruvi.**

## APIs
Vitruvi uses a RESTful API to interact with its services. It uses standard HTTP requests and responses with JSON objects.

## Scripting
Vitruvi has a scripting engine that allows for various actions to be automated inside of Vitruvi. 

Scripts are powerful and fast as they run on Vitruvi's servers and can access data far quicker than calling remote APIs. Unfortunately, due to their nature, writing scripts is the solely the domain of Vitruvi Professional Services and not something our clients can access. 

If you would like to explore the use of scripts to automate tasks, please contact your Customer Success Manager for more details.

Aside from performance, the other advantage of scripts are they are very tightly integrated with Vitruvi so that they can be triggered automatically upon certain actions in the application. These include:

- [Custom actions](Scripting%20Custom%20Actions) - Scripts that are added to drop down menus in Vitruvi in the item grids.
- [Events](Scripting%20Events) - Scripts that are triggered automatically when data in Vitruvi is added, updated or deleted.
- [Service Hooks](Scripting%20Service%20Hooks) - Scripts that get executed on a set schedule or triggered from an external API call.

## Power Query
Tools such as Power BI, Excel and Microsoft Power Apps all use Power Query as a tool to retrieve and pre-process data prior to passing it in to applications like Excel or Power BI. It is often described as a data transformation and data preparation engine.

_As of Excel 2016, Power Query is included automatically with the Excel installation. Prior to Excel 2016 it was a standalone installation._

Power Query can be used to get Vitruvi data into tables in Excel and Power BI for further reporting and analysis.

