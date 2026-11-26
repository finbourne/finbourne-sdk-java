# com.finbourne.sdk.services.luminesce.model.CustomMultiQueryExport
classname CustomMultiQueryExport
Where (and how) to save the results of a custom multi-query to Drive, as one file, once its queries are done: the same as calling `api/MultiQueryBackground/{executionId}/drive` then, which may still be called as often as wanted.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**driveLocationAndFileName** | **String** | Location and file name within Drive to save to. Missing paths will be created, and extension (if given) will be ignored and inferred from the format (zip where several results are zipped). May contain the placeholders &#x60;{executionId}&#x60;, &#x60;{date:format}&#x60; (when the queries started, UTC, e.g. &#x60;{date:yyyyMMdd}&#x60;) and &#x60;{param:name}&#x60; (the value of a scalar parameter). | [optional] [default to String]
**format** | [**ExportType**](ExportType.md) |  | [optional] [default to ExportType]
**mayOverwrite** | **Boolean** | If there is an existing file at the location with the same name should it be overwritten (rather than the export failing)?  False by default. | [optional] [default to Boolean]
**driveTemplateLocation** | **String** | Drive path and full file name including extension of a template to export with.  Only Excel and Pdf exports support templates. | [optional] [default to String]
**dateTimeFormat** | **String** | Format to apply for DateTime data, leaving blank gives the Luminesce Exporter default, currently &#x60;yyyy-MM-dd HH:mm:ss.fff&#x60; | [optional] [default to String]
**whenSomeFail** | **Boolean** | Should the results of the queries that succeeded still be saved when others did not?  False by default, meaning nothing is saved then. Either way the multi-query as a whole is reported as failed. | [optional] [default to Boolean]
**includeFormatting** | **Boolean** | Should the result of each query be formatted as the grid shows it?  False by default. Each is then formatted as its query&#39;s &#x60;gridState&#x60; says, else (for a query of a Saved Query) as that Saved Query&#39;s does, as &#x60;PUT {executionId}/drive&#x60; formats them - but neither sorted nor filtered. Without &#x60;features&#x60;, ignored for a format that was not formatted before they could be chosen (all but csv, pipe, json (&#x60;JsonProper&#x60; or &#x60;JsonProperByTable&#x60;), xml and excel), when the results are saved as they are. | [optional] [default to Boolean]
**features** | **String** | Any combination of &#x60;none&#x60;, &#x60;sort&#x60;, &#x60;filter&#x60;, &#x60;links&#x60;, &#x60;textAndNumeric&#x60;, &#x60;fullColumnAggregations&#x60;, &#x60;grouping&#x60;, &#x60;columnProperties&#x60;, &#x60;colors&#x60;, separated by commas (e.g. &#x60;sort, filter&#x60;). | [optional] [default to String]
**timezone** | **String** | The IANA timezone the &#x60;dateTime&#x60; columns of every formatted result are shown in, e.g. &#x60;Europe/London&#x60;: UTC if not given. Only used when &#x60;includeFormatting&#x60;. | [optional] [default to String]
**locale** | **String** | The BCP-47 locale the numbers of every formatted result are shown in (their decimal and thousands separators), and the &#x60;L&#x60; date format is of, e.g. &#x60;en-GB&#x60;: invariant if not given.  Only used when &#x60;includeFormatting&#x60;. | [optional] [default to String]

```java
import com.finbourne.sdk.services.luminesce.model.CustomMultiQueryExport;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String driveLocationAndFileName = "example driveLocationAndFileName";
ExportType @javax.annotation.Nullable Boolean mayOverwrite = true;
@javax.annotation.Nullable String driveTemplateLocation = "example driveTemplateLocation";
@javax.annotation.Nullable String dateTimeFormat = "example dateTimeFormat";
@javax.annotation.Nullable Boolean whenSomeFail = true;
@javax.annotation.Nullable Boolean includeFormatting = true;
String features = "example features";
@javax.annotation.Nullable String timezone = "example timezone";
@javax.annotation.Nullable String locale = "example locale";


CustomMultiQueryExport customMultiQueryExportInstance = new CustomMultiQueryExport()
    .driveLocationAndFileName(driveLocationAndFileName)
    .format(format)
    .mayOverwrite(mayOverwrite)
    .driveTemplateLocation(driveTemplateLocation)
    .dateTimeFormat(dateTimeFormat)
    .whenSomeFail(whenSomeFail)
    .includeFormatting(includeFormatting)
    .features(features)
    .timezone(timezone)
    .locale(locale);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)