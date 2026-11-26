# com.finbourne.sdk.services.luminesce.model.DownloadMultiQueryResultsRequest
classname DownloadMultiQueryResultsRequest
How to download the results of a custom multi-query as one file: in what format, and each formatted as the grid shows it (as far as the format supports it), as a custom multi-query saved in Workspaces keeps it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**format** | [**ExportType**](ExportType.md) |  | [optional] [default to ExportType]
**fileName** | **String** | Name of the file (without extension).  Defaults to &#x60;{executionId}&#x60;. May contain the placeholders &#x60;{executionId}&#x60;, &#x60;{date:format}&#x60; (when the queries started, UTC, e.g. &#x60;{date:yyyyMMdd}&#x60;) and &#x60;{param:name}&#x60; (the value of a scalar parameter). | [optional] [default to String]
**dateTimeFormat** | **String** | Format to apply for DateTime data not otherwise formatted, leaving blank gives the Luminesce Exporter default, currently &#x60;yyyy-MM-dd HH:mm:ss.fff&#x60; | [optional] [default to String]
**loadWaitMilliseconds** | **Integer** | Optional maximum additional wait period for post execution platform processing. | [optional] [default to Integer]
**timezone** | **String** | The IANA timezone the &#x60;dateTime&#x60; columns of every formatted result are shown in, e.g. &#x60;Europe/London&#x60;: UTC if not given | [optional] [default to String]
**locale** | **String** | The BCP-47 locale the numbers of every formatted result are shown in (their decimal and thousands separators), and the &#x60;L&#x60; date format is of, e.g. &#x60;en-GB&#x60;: invariant if not given | [optional] [default to String]
**queries** | [**List&lt;CustomMultiQueryResultFormatting&gt;**](CustomMultiQueryResultFormatting.md) | How the result of each query is exported, by its name: as the &#x60;queries&#x60; of a custom multi-query saved in Workspaces keep their &#x60;gridState&#x60;.  A query not given here is exported as it is, unless it is of a Saved Query, when it is shown as that is. | [optional] [default to List<CustomMultiQueryResultFormatting>]

```java
import com.finbourne.sdk.services.luminesce.model.DownloadMultiQueryResultsRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

ExportType @javax.annotation.Nullable String fileName = "example fileName";
@javax.annotation.Nullable String dateTimeFormat = "example dateTimeFormat";
Integer loadWaitMilliseconds = new Integer("100.00");
@javax.annotation.Nullable String timezone = "example timezone";
@javax.annotation.Nullable String locale = "example locale";
@javax.annotation.Nullable List<CustomMultiQueryResultFormatting> queries = new List<CustomMultiQueryResultFormatting>();


DownloadMultiQueryResultsRequest downloadMultiQueryResultsRequestInstance = new DownloadMultiQueryResultsRequest()
    .format(format)
    .fileName(fileName)
    .dateTimeFormat(dateTimeFormat)
    .loadWaitMilliseconds(loadWaitMilliseconds)
    .timezone(timezone)
    .locale(locale)
    .queries(queries);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)