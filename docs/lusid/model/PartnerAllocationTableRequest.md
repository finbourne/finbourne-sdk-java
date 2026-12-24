# com.finbourne.sdk.services.lusid.model.PartnerAllocationTableRequest
classname PartnerAllocationTableRequest
The request to supply a partner allocation table for a partnership fund: the amounts of one period's profit and  loss that each investor record takes exactly, bucket by bucket.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **String** | The code of the table. Together with the scope of the fund this uniquely identifies the table. | [default to String]
**periodStart** | [**OffsetDateTime**](OffsetDateTime.md) | The start of the period the amounts belong to, exclusive. A date: midnight UTC. | [default to OffsetDateTime]
**periodEnd** | [**OffsetDateTime**](OffsetDateTime.md) | The end of the period the amounts belong to, inclusive. A date: midnight UTC. A fund has one table for a period. | [default to OffsetDateTime]
**complete** | **Boolean** | Whether the rows are the whole of the period&#39;s allocation in every bucket, so nothing is left to share. Defaults to false. | [optional] [default to Boolean]
**completeBuckets** | **List&lt;String&gt;** | The buckets the rows are the whole of the period&#39;s allocation in, where the table is not complete as a whole. | [optional] [default to List<String>]
**rows** | [**List&lt;PartnerAllocationTableRow&gt;**](PartnerAllocationTableRow.md) | The amounts supplied, in the order they were supplied. | [default to List<PartnerAllocationTableRow>]

```java
import com.finbourne.sdk.services.lusid.model.PartnerAllocationTableRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String code = "example code";
OffsetDateTime periodStart = OffsetDateTime.now();
OffsetDateTime periodEnd = OffsetDateTime.now();
Boolean complete = true;
@javax.annotation.Nullable List<String> completeBuckets = new List<String>();
List<PartnerAllocationTableRow> rows = new List<PartnerAllocationTableRow>();


PartnerAllocationTableRequest partnerAllocationTableRequestInstance = new PartnerAllocationTableRequest()
    .code(code)
    .periodStart(periodStart)
    .periodEnd(periodEnd)
    .complete(complete)
    .completeBuckets(completeBuckets)
    .rows(rows);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)