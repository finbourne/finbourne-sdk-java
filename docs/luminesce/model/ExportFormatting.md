# com.finbourne.sdk.services.luminesce.model.ExportFormatting
classname ExportFormatting

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**timezone** | **String** |  | [optional] [default to String]
**locale** | **String** |  | [optional] [default to String]
**context** | [**ExportContext**](ExportContext.md) |  | [optional] [default to ExportContext]
**table** | [**ExportTable**](ExportTable.md) |  | [optional] [default to ExportTable]
**features** | **String** | Any combination of &#x60;none&#x60;, &#x60;sort&#x60;, &#x60;filter&#x60;, &#x60;links&#x60;, &#x60;textAndNumeric&#x60;, &#x60;fullColumnAggregations&#x60;, &#x60;grouping&#x60;, &#x60;columnProperties&#x60;, &#x60;colors&#x60;, separated by commas (e.g. &#x60;sort, filter&#x60;). | [optional] [default to String]

```java
import com.finbourne.sdk.services.luminesce.model.ExportFormatting;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String timezone = "example timezone";
@javax.annotation.Nullable String locale = "example locale";
ExportContext context = new ExportContext();
ExportTable table = new ExportTable();
String features = "example features";


ExportFormatting exportFormattingInstance = new ExportFormatting()
    .timezone(timezone)
    .locale(locale)
    .context(context)
    .table(table)
    .features(features);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)