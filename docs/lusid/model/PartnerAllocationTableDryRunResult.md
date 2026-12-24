# com.finbourne.sdk.services.lusid.model.PartnerAllocationTableDryRunResult
classname PartnerAllocationTableDryRunResult
The dry run of a partner allocation table: the table as the dry run left it, the period's allocation with the  table's rows applied, and what became of each bucket the table holds. Nothing is booked.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**table** | [**PartnerAllocationTable**](PartnerAllocationTable.md) |  | [default to PartnerAllocationTable]
**run** | [**PartnerAllocationRunResult**](PartnerAllocationRunResult.md) |  | [default to PartnerAllocationRunResult]
**buckets** | [**List&lt;PartnerAllocationTableBucketOutcome&gt;**](PartnerAllocationTableBucketOutcome.md) | What became of each bucket the table holds. | [default to List<PartnerAllocationTableBucketOutcome>]

```java
import com.finbourne.sdk.services.lusid.model.PartnerAllocationTableDryRunResult;
import java.util.*;
import java.lang.System;
import java.net.URI;

PartnerAllocationTable table = new PartnerAllocationTable();
PartnerAllocationRunResult run = new PartnerAllocationRunResult();
List<PartnerAllocationTableBucketOutcome> buckets = new List<PartnerAllocationTableBucketOutcome>();


PartnerAllocationTableDryRunResult partnerAllocationTableDryRunResultInstance = new PartnerAllocationTableDryRunResult()
    .table(table)
    .run(run)
    .buckets(buckets);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)