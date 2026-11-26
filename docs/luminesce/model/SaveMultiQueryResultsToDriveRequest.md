# com.finbourne.sdk.services.luminesce.model.SaveMultiQueryResultsToDriveRequest
classname SaveMultiQueryResultsToDriveRequest
Where (and how) to save the results of a custom multi-query to Drive as one file: the body equivalent of the query parameters of `GET api/MultiQueryBackground/{executionId}/drive`, each result formatted as `PUT {executionId}/download` formats it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**driveLocationAndFileName** | **String** | Location and file name within Drive where this should be saved to. Missing paths will be created, and extension (if given) will be ignored and inferred from the chosen format (zip where several results are zipped). May contain the placeholders &#x60;{executionId}&#x60;, &#x60;{date:format}&#x60; (when the queries started, UTC, e.g. &#x60;{date:yyyyMMdd}&#x60;) and &#x60;{param:name}&#x60; (the value of a scalar parameter). | [default to String]
**mayOverwrite** | **Boolean** | If there is an existing file at the requested location with the same name should this be overridden, or an error returned? False by default. | [optional] [default to Boolean]
**format** | [**ExportType**](ExportType.md) |  | [optional] [default to ExportType]
**driveTemplateLocation** | **String** | Drive path and full file name including extension to be used for the export. Only some export types support templates, such as Excel and Pdf, and this will need to match the format type, if given. A formatted excel save may not start from a template, so none of the results are formatted as their Saved Queries are. | [optional] [default to String]
**dateTimeFormat** | **String** | Format to apply for DateTime data not otherwise formatted, leaving blank gives the Luminesce Exporter default, currently &#x60;yyyy-MM-dd HH:mm:ss.fff&#x60; | [optional] [default to String]
**loadWaitMilliseconds** | **Integer** | Optional maximum additional wait period for post execution platform processing. | [optional] [default to Integer]
**timezone** | **String** | The IANA timezone the &#x60;dateTime&#x60; columns of every formatted result are shown in, e.g. &#x60;Europe/London&#x60;: UTC if not given | [optional] [default to String]
**locale** | **String** | The BCP-47 locale the numbers of every formatted result are shown in (their decimal and thousands separators), and the &#x60;L&#x60; date format is of, e.g. &#x60;en-GB&#x60;: invariant if not given | [optional] [default to String]
**queries** | [**List&lt;CustomMultiQueryResultFormatting&gt;**](CustomMultiQueryResultFormatting.md) | How the result of each query is exported, by its name, as for &#x60;PUT {executionId}/download&#x60; | [optional] [default to List<CustomMultiQueryResultFormatting>]

```java
import com.finbourne.sdk.services.luminesce.model.SaveMultiQueryResultsToDriveRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String driveLocationAndFileName = "example driveLocationAndFileName";
Boolean mayOverwrite = true;
ExportType @javax.annotation.Nullable String driveTemplateLocation = "example driveTemplateLocation";
@javax.annotation.Nullable String dateTimeFormat = "example dateTimeFormat";
Integer loadWaitMilliseconds = new Integer("100.00");
@javax.annotation.Nullable String timezone = "example timezone";
@javax.annotation.Nullable String locale = "example locale";
@javax.annotation.Nullable List<CustomMultiQueryResultFormatting> queries = new List<CustomMultiQueryResultFormatting>();


SaveMultiQueryResultsToDriveRequest saveMultiQueryResultsToDriveRequestInstance = new SaveMultiQueryResultsToDriveRequest()
    .driveLocationAndFileName(driveLocationAndFileName)
    .mayOverwrite(mayOverwrite)
    .format(format)
    .driveTemplateLocation(driveTemplateLocation)
    .dateTimeFormat(dateTimeFormat)
    .loadWaitMilliseconds(loadWaitMilliseconds)
    .timezone(timezone)
    .locale(locale)
    .queries(queries);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)