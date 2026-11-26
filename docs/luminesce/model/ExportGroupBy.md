# com.finbourne.sdk.services.luminesce.model.ExportGroupBy
classname ExportGroupBy

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**groupKeys** | **List&lt;String&gt;** |  | [optional] [default to List<String>]
**dateParts** | **Map&lt;String, String&gt;** |  | [optional] [default to Map<String, String>]

```java
import com.finbourne.sdk.services.luminesce.model.ExportGroupBy;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable List<String> groupKeys = new List<String>();
@javax.annotation.Nullable Map<String, String> dateParts = new Map<String, String>();


ExportGroupBy exportGroupByInstance = new ExportGroupBy()
    .groupKeys(groupKeys)
    .dateParts(dateParts);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)