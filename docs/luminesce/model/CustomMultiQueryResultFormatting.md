# com.finbourne.sdk.services.luminesce.model.CustomMultiQueryResultFormatting
classname CustomMultiQueryResultFormatting
How the result of one query of a custom multi-query is exported: formatted as its `gridState` says (as a custom multi-query saved in Workspaces keeps it for each of its queries), and its rows sorted and filtered.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** | The name of the query, as it was given in the custom multi-query (ignoring case) | [default to String]
**gridState** | [**ExportGridState**](ExportGridState.md) |  | [optional] [default to ExportGridState]
**sortBy** | **String** | Order its rows by these fields, as the &#x60;sortBy&#x60; of &#x60;PUT api/SqlBackground/{executionId}/download&#x60;. Default is null, the sort order of the query itself. | [optional] [default to String]
**filter** | **String** | An ODATA filter of its rows, as the &#x60;filter&#x60; of &#x60;PUT api/SqlBackground/{executionId}/download&#x60; | [optional] [default to String]
**sqlFilter** | **String** | A raw SQL filter of its rows, as the &#x60;sqlFilter&#x60; of &#x60;PUT api/SqlBackground/{executionId}/download&#x60; | [optional] [default to String]
**features** | **String** | Any combination of &#x60;none&#x60;, &#x60;sort&#x60;, &#x60;filter&#x60;, &#x60;links&#x60;, &#x60;textAndNumeric&#x60;, &#x60;fullColumnAggregations&#x60;, &#x60;grouping&#x60;, &#x60;columnProperties&#x60;, &#x60;colors&#x60;, separated by commas (e.g. &#x60;sort, filter&#x60;). | [optional] [default to String]

```java
import com.finbourne.sdk.services.luminesce.model.CustomMultiQueryResultFormatting;
import java.util.*;
import java.lang.System;
import java.net.URI;

String name = "example name";
ExportGridState gridState = new ExportGridState();
@javax.annotation.Nullable String sortBy = "example sortBy";
@javax.annotation.Nullable String filter = "example filter";
@javax.annotation.Nullable String sqlFilter = "example sqlFilter";
String features = "example features";


CustomMultiQueryResultFormatting customMultiQueryResultFormattingInstance = new CustomMultiQueryResultFormatting()
    .name(name)
    .gridState(gridState)
    .sortBy(sortBy)
    .filter(filter)
    .sqlFilter(sqlFilter)
    .features(features);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)