# com.finbourne.sdk.services.lusid.model.RecAdoptedResultCounts
classname RecAdoptedResultCounts
Counts for the results of earlier instances that a result set currently adopts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **Integer** | The number of results this result set currently adopts. | [default to Integer]
**byReviewStatus** | [**RecResultCountByReviewStatus**](RecResultCountByReviewStatus.md) |  | [default to RecResultCountByReviewStatus]
**openExceptions** | [**RecOpenExceptionCounts**](RecOpenExceptionCounts.md) |  | [default to RecOpenExceptionCounts]
**closedExceptions** | [**RecClosedExceptionCounts**](RecClosedExceptionCounts.md) |  | [default to RecClosedExceptionCounts]

```java
import com.finbourne.sdk.services.lusid.model.RecAdoptedResultCounts;
import java.util.*;
import java.lang.System;
import java.net.URI;

Integer total = new Integer("100.00");
RecResultCountByReviewStatus byReviewStatus = new RecResultCountByReviewStatus();
RecOpenExceptionCounts openExceptions = new RecOpenExceptionCounts();
RecClosedExceptionCounts closedExceptions = new RecClosedExceptionCounts();


RecAdoptedResultCounts recAdoptedResultCountsInstance = new RecAdoptedResultCounts()
    .total(total)
    .byReviewStatus(byReviewStatus)
    .openExceptions(openExceptions)
    .closedExceptions(closedExceptions);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)