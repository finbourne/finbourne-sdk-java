# com.finbourne.sdk.services.lusid.model.SaveAllocationsRequest
classname SaveAllocationsRequest
The request body for the SaveAllocations endpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**placements** | [**List&lt;PlacementAllocationsToSave&gt;**](PlacementAllocationsToSave.md) | The placements to save allocations for, each with the full set of allocations it is to hold. | [default to List<PlacementAllocationsToSave>]

```java
import com.finbourne.sdk.services.lusid.model.SaveAllocationsRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<PlacementAllocationsToSave> placements = new List<PlacementAllocationsToSave>();


SaveAllocationsRequest saveAllocationsRequestInstance = new SaveAllocationsRequest()
    .placements(placements);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)