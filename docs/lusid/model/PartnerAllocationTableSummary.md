# com.finbourne.sdk.services.lusid.model.PartnerAllocationTableSummary
classname PartnerAllocationTableSummary
A partner allocation table as a list of a fund's tables gives it: everything of the stored table but its rows,  with how many rows it has. The rows are read by getting the table.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**fundId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**periodStart** | [**OffsetDateTime**](OffsetDateTime.md) | The start of the period the amounts belong to, exclusive. A date: midnight UTC. | [default to OffsetDateTime]
**periodEnd** | [**OffsetDateTime**](OffsetDateTime.md) | The end of the period the amounts belong to, inclusive. A date: midnight UTC. A fund has one table for a period. | [default to OffsetDateTime]
**complete** | **Boolean** | Whether the rows are the whole of the period&#39;s allocation in every bucket, so nothing is left to share. Defaults to false. | [default to Boolean]
**completeBuckets** | **List&lt;String&gt;** | The buckets the rows are the whole of the period&#39;s allocation in, where the table is not complete as a whole. | [default to List<String>]
**rowCount** | **Integer** | How many rows the table has. Get the table to read them. | [default to Integer]
**status** | **String** | Where the table is in its life. Available values: Draft, Computed, Booked, Reversed. A table is a Draft when it is created and when its content is replaced, and Computed once a dry run of it has passed. | [default to String]
**version** | **Integer** | Counts the contents the table has held: 1 when it is created, and one more each time its content is replaced. A change of status alone leaves it as it is. | [default to Integer]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt datetime at which the table reads this way. | [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.lusid.model.PartnerAllocationTableSummary;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId id = new ResourceId();
ResourceId fundId = new ResourceId();
OffsetDateTime periodStart = OffsetDateTime.now();
OffsetDateTime periodEnd = OffsetDateTime.now();
Boolean complete = true;
List<String> completeBuckets = new List<String>();
Integer rowCount = new Integer("100.00");
String status = "example status";
Integer version = new Integer("100.00");
OffsetDateTime asAt = OffsetDateTime.now();


PartnerAllocationTableSummary partnerAllocationTableSummaryInstance = new PartnerAllocationTableSummary()
    .id(id)
    .fundId(fundId)
    .periodStart(periodStart)
    .periodEnd(periodEnd)
    .complete(complete)
    .completeBuckets(completeBuckets)
    .rowCount(rowCount)
    .status(status)
    .version(version)
    .asAt(asAt);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)