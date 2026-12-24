# com.finbourne.sdk.services.lusid.model.PartnerAllocationTableContentRequest
classname PartnerAllocationTableContentRequest
The request to replace the content of a partner allocation table: its declarations of completeness and its rows.  The table keeps its fund and its period.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**complete** | **Boolean** | Whether the rows are the whole of the period&#39;s allocation in every bucket, so nothing is left to share. Defaults to false. | [optional] [default to Boolean]
**completeBuckets** | **List&lt;String&gt;** | The buckets the rows are the whole of the period&#39;s allocation in, where the table is not complete as a whole. | [optional] [default to List<String>]
**rows** | [**List&lt;PartnerAllocationTableRow&gt;**](PartnerAllocationTableRow.md) | The amounts supplied, in the order they were supplied. | [default to List<PartnerAllocationTableRow>]

```java
import com.finbourne.sdk.services.lusid.model.PartnerAllocationTableContentRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

Boolean complete = true;
@javax.annotation.Nullable List<String> completeBuckets = new List<String>();
List<PartnerAllocationTableRow> rows = new List<PartnerAllocationTableRow>();


PartnerAllocationTableContentRequest partnerAllocationTableContentRequestInstance = new PartnerAllocationTableContentRequest()
    .complete(complete)
    .completeBuckets(completeBuckets)
    .rows(rows);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)