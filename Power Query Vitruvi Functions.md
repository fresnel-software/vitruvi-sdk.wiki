# Vitruvi Functions

To help clients getting started in querying data from Vitruvi APIs, 2 example methods have been provided. The first method is used when querying data from the RAW APIs, while the second is used for querying data from the _Query APIs as described in the [API documentation](API%20Overview).

BOTH functions require 3 additional parameters to be defined in Power Query (Note: these are case sensitive):

1. TEST_MODE - (Boolean) When set to TRUE, the query functions will only retrieve 1 page of data from the API. This is useful when doing initial development of the Power Query model to speed up the calls to the API and only retrieve data required to explore the APIs model, debug or fix errors and fine tune the field selection and data filtering parameters. Set to FALSE when the model is intended to go into production to retrieve all pages of results.
1. WorkspaceURL - (Text) The URL of the API for your workspace. Usually in the format: "https://MY_WORKSPACE.api.vitruvi.cc/".
1. Token - (Text) The API security token. If you do not have a token, one will need to be requested from your Vitruvi representative.


## Function 1: fVitruviPagedRawQuery
```
(
    ApiPath as text,
    EntitiesPerPage as number,
    optional FilterCriteria as nullable record,
    optional FieldList as nullable list,
    optional DisplayNameList as nullable list
  ) => 
  let
    
    /**********************************************************************
     *  Note: This function assumes there is are 2 parameters already 
     *  defined - `WorkspaceURL` with the full path to the workspace URL
     *  (i.e. https://myWorkspace.api.vitruvi.cc) and `Token` with the 
     *  system generated auth token string.
     * 
     * If these two parameters do not exist or are named differently, the
     * lines below must be modified accordingly.
    ***********************************************************************/
    
    BaseURL = WorkspaceURL,
    AuthToken = "Bearer " & Token,
    
    /**********************************************************************/


    FieldSelection  = 
        if FieldList = null then
          null
        else
          if List.Count(FieldList) = 0 then
            null
          else
            Text.Combine(FieldList,","),
    Fields = if FieldList = null then null else [fields=FieldSelection],
    
    //some helper functions to call iteratively
    GetJson = (postData) =>
        let 
            Options = [
                        RelativePath=ApiPath,
                        Headers=[ #"Authorization" = AuthToken, Accept="application/json", #"X-HTTP-Method-Override"="GET", #"Content-Type"="application/x-www-form-urlencoded"],
                        Content=Text.ToBinary(Uri.BuildQueryString( postData ))
                      ],
            RawData = Web.Contents(BaseURL, Options),
            Json    = Json.Document(RawData)
        in  Json,
 
    GetOnePage = (QueryParams) as record =>
        let
            Source  = GetJson(QueryParams),
            data    = try Source[results] otherwise null,
            next    = try Source[next] otherwise null,
            res     = [Data=data, Next=next]
        in res,
    
    GetQueryParams = (Index) =>
        let 
            Offset  = [offset=Text.From(Index * EntitiesPerPage)],
            Limit   = [limit=Text.From(EntitiesPerPage)],
            Param = Record.Combine(
                                    List.RemoveNulls(
                                      {Limit, Offset, Fields, FilterCriteria}
                                    )
                                  ),
            ParamAsJson = Json.FromValue(Param)
        in Param,
    
    AddColumnFromList = ( targetTable as table, nameForColumn as text, listForColumnValues as list) as table =>
        let 
            tempTable = Table.FromColumns({listForColumnValues}, {nameForColumn}),
            tempTableWithIndex = Table.AddIndexColumn(tempTable, "joinIndex", 0, 1),
            targetTableWithIndex = Table.AddIndexColumn(targetTable, "joinIndex", 0, 1),
            joinedTable = Table.Join(targetTableWithIndex , "joinIndex", tempTableWithIndex , "joinIndex", JoinSide.Left),
            joinedTableWithoutIndex = Table.RemoveColumns(joinedTable, "joinIndex")
        in 
            joinedTableWithoutIndex,

    Pages =
        List.Generate(
            //  initial function
            () => [
                i=0, 
                lastPage = false, 
                res = GetOnePage(GetQueryParams(i))
            ],                                                      
            
            //  condition function
            each [res][Next] <> null or not [lastPage],              
            
            //  next function
            each [
                i=[i]+1, 
                lastPage = if [res][Next] = null then true else false, 
                res = GetOnePage(GetQueryParams(i))
            ],    
            
            //  selector
            each [res][Data]                                        
        ),

    NoData    = List.First(Pages) = null,
    CleansedPages   = 
        if NoData then
          {{[
            Data = "No Data Available. Please check that the URL and authorization token are correct and the filters are appropriate."
          ]}}
        else
          Pages,
    Entities  = List.Union(CleansedPages),
    Table     = Table.FromList(Entities, Splitter.SplitByNothing(), null, null, ExtraValues.Error),
    ExpandedFieldList = 
        if FieldList = null or List.Count(FieldList) = 0 or NoData then
          Record.FieldNames( Table{0}[Column1] )
        else
          FieldList,
    ExpandedDisplayNameList =
        if DisplayNameList = null or List.Count(DisplayNameList) = 0 or NoData then
          ExpandedFieldList
        else
          DisplayNameList,
    ExpandedJSON= Table.ExpandRecordColumn(Table, "Column1", ExpandedFieldList, ExpandedDisplayNameList)

in
    ExpandedJSON
```

This function takes 2 manditory arguments
 - APIPath - the path to the RAW endpoint that is being queried (see [Raw API Models](Raw%20API%20Models)).
 - EntitiesPerPage - the number of records per page to return (see [API Paging](API%20Paging)). 

There are 3 additional optional arguments
 - FilterCriteria - a `record` containing the filters to send to the Raw endpoint (see [API Filtering Raw APIs](API%20Filtering%20Raw%20APIs)). Set to `null` if no filter is to be used.
 - FieldList - a `list` containing the names of the fields returned by the API. Effectively the `SELECT` part of the query. Set to `null` to return all fields.
 - DisplayNameList - a `list` containing the display names corresponding to the fields provided in the `FieldList`. This helps save a step in the process by making it easyier to rename fields automatically in the function. Set to `null` to default the display names to their original field names.


4. Query function (automatic paging, renaming and expanding)
5. Hierarchy Flattening (Regions)
6. 