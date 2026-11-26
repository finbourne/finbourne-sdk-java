# com.finbourne.sdk.services.luminesce.model.ExportContext
classname ExportContext

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**groupBy** | [**ExportGroupBy**](ExportGroupBy.md) |  | [optional] [default to ExportGroupBy]
**values** | [**List&lt;ExportAggregate&gt;**](ExportAggregate.md) |  | [optional] [default to List<ExportAggregate>]
**valuePlacements** | **Map&lt;String, String&gt;** |  | [optional] [default to Map<String, String>]

```java
import com.finbourne.sdk.services.luminesce.model.ExportContext;
import java.util.*;
import java.lang.System;
import java.net.URI;

ExportGroupBy groupBy = new ExportGroupBy();
@javax.annotation.Nullable List<ExportAggregate> values = new List<ExportAggregate>();
@javax.annotation.Nullable Map<String, String> valuePlacements = new Map<String, String>();


ExportContext exportContextInstance = new ExportContext()
    .groupBy(groupBy)
    .values(values)
    .valuePlacements(valuePlacements);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)