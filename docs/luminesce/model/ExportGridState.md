# com.finbourne.sdk.services.luminesce.model.ExportGridState
classname ExportGridState

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**context** | [**ExportContext**](ExportContext.md) |  | [optional] [default to ExportContext]
**table** | [**ExportTable**](ExportTable.md) |  | [optional] [default to ExportTable]

```java
import com.finbourne.sdk.services.luminesce.model.ExportGridState;
import java.util.*;
import java.lang.System;
import java.net.URI;

ExportContext context = new ExportContext();
ExportTable table = new ExportTable();


ExportGridState exportGridStateInstance = new ExportGridState()
    .context(context)
    .table(table);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)