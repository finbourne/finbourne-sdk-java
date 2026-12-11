# com.finbourne.sdk.services.workflow.model.LuminesceMultiQueryResponse
classname LuminesceMultiQueryResponse
Readonly configuration for the Luminesce custom multi-query Worker

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **String** | The type of worker | [optional] [default to String]
**workspaceKey** | **String** | The Workspaces key of the multi-query the worker runs | [optional] [default to String]
**driveLocationAndFileName** | **String** | Where in Drive the results are saved, which may contain placeholders | [optional] [default to String]
**format** | **String** | The format the results are saved in, csv when not given | [optional] [default to String]
**mayOverwrite** | **Boolean** | Whether an existing file of the same name may be overwritten | [optional] [default to Boolean]
**driveTemplateLocation** | **String** | The Drive path of the template the results are saved with | [optional] [default to String]
**dateTimeFormat** | **String** | The format DateTime values are written in | [optional] [default to String]
**whenSomeFail** | **Boolean** | Whether the results of the queries that succeeded are still saved when others did not | [optional] [default to Boolean]
**keepForSeconds** | **Integer** | How long Luminesce keeps the results once done, in seconds | [optional] [default to Integer]
**ignoreLastSavedValues** | **Boolean** | Whether the scalar parameter values and export settings saved with the multi-query when it was last used are ignored | [optional] [default to Boolean]
**includeFormatting** | **Boolean** | Whether each result is saved formatted as the grid shows it | [optional] [default to Boolean]
**features** | **String** | Which ways each formatted result is shaped, separated by commas | [optional] [default to String]
**timezone** | **String** | The IANA time zone the date and time columns of each formatted result are shown in | [optional] [default to String]
**locale** | **String** | The BCP-47 locale the numbers of each formatted result are shown in | [optional] [default to String]

```java
import com.finbourne.sdk.services.workflow.model.LuminesceMultiQueryResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String type = "example type";
@javax.annotation.Nullable String workspaceKey = "example workspaceKey";
@javax.annotation.Nullable String driveLocationAndFileName = "example driveLocationAndFileName";
@javax.annotation.Nullable String format = "example format";
@javax.annotation.Nullable Boolean mayOverwrite = true;
@javax.annotation.Nullable String driveTemplateLocation = "example driveTemplateLocation";
@javax.annotation.Nullable String dateTimeFormat = "example dateTimeFormat";
@javax.annotation.Nullable Boolean whenSomeFail = true;
Integer keepForSeconds = new Integer("100.00");
@javax.annotation.Nullable Boolean ignoreLastSavedValues = true;
@javax.annotation.Nullable Boolean includeFormatting = true;
@javax.annotation.Nullable String features = "example features";
@javax.annotation.Nullable String timezone = "example timezone";
@javax.annotation.Nullable String locale = "example locale";


LuminesceMultiQueryResponse luminesceMultiQueryResponseInstance = new LuminesceMultiQueryResponse()
    .type(type)
    .workspaceKey(workspaceKey)
    .driveLocationAndFileName(driveLocationAndFileName)
    .format(format)
    .mayOverwrite(mayOverwrite)
    .driveTemplateLocation(driveTemplateLocation)
    .dateTimeFormat(dateTimeFormat)
    .whenSomeFail(whenSomeFail)
    .keepForSeconds(keepForSeconds)
    .ignoreLastSavedValues(ignoreLastSavedValues)
    .includeFormatting(includeFormatting)
    .features(features)
    .timezone(timezone)
    .locale(locale);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)