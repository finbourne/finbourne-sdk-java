# com.finbourne.sdk.services.lusid.model.PlacementAllocationsToSave
classname PlacementAllocationsToSave
The allocations to save for one placement.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**placementId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**cancelAndCorrect** | **Boolean** | Whether allocations that already have booked transactions may be changed. When true they are saved like any  other and the transactions booked against the placement&#39;s allocations are cancelled, so a subsequent call to  BookTransactions books corrected ones. When false they are left untouched and reported as skipped.  Defaults to true. | [optional] [default to Boolean]
**allocations** | [**List&lt;AllocationRequest&gt;**](AllocationRequest.md) | The allocations to save, as RunAllocationService or RunAllocationServiceWithWeights returned them with any  changes made. Each has to name the placement. One whose identifier carries the \&quot;preview-\&quot; prefix of a dry  run is created under a new identifier; any other has to be an allocation the placement already has, and is  updated. An allocation given without a state has its state set from its quantity. The placement&#39;s  allocations that are not given are left as they are. | [default to List<AllocationRequest>]

```java
import com.finbourne.sdk.services.lusid.model.PlacementAllocationsToSave;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId placementId = new ResourceId();
Boolean cancelAndCorrect = true;
List<AllocationRequest> allocations = new List<AllocationRequest>();


PlacementAllocationsToSave placementAllocationsToSaveInstance = new PlacementAllocationsToSave()
    .placementId(placementId)
    .cancelAndCorrect(cancelAndCorrect)
    .allocations(allocations);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)