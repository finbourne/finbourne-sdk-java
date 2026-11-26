# com.finbourne.sdk.services.luminesce.model.ExportTable
classname ExportTable

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hiddenColumns** | **List&lt;String&gt;** |  | [optional] [default to List<String>]
**renamedColumns** | **Map&lt;String, String&gt;** |  | [optional] [default to Map<String, String>]
**formatting** | [**List&lt;ExportColumnFormatting&gt;**](ExportColumnFormatting.md) |  | [optional] [default to List<ExportColumnFormatting>]

```java
import com.finbourne.sdk.services.luminesce.model.ExportTable;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable List<String> hiddenColumns = new List<String>();
@javax.annotation.Nullable Map<String, String> renamedColumns = new Map<String, String>();
@javax.annotation.Nullable List<ExportColumnFormatting> formatting = new List<ExportColumnFormatting>();


ExportTable exportTableInstance = new ExportTable()
    .hiddenColumns(hiddenColumns)
    .renamedColumns(renamedColumns)
    .formatting(formatting);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)