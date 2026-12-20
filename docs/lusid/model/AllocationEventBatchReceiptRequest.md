# com.finbourne.sdk.services.lusid.model.AllocationEventBatchReceiptRequest
classname AllocationEventBatchReceiptRequest
The request used to record cash received from several investors against one booked capital call.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**receipts** | [**List&lt;AllocationEventReceiptRequest&gt;**](AllocationEventReceiptRequest.md) | The receipts to record, between 1 and 500. Each carries a reference, and each is from a different investor record. | [default to List<AllocationEventReceiptRequest>]

```java
import com.finbourne.sdk.services.lusid.model.AllocationEventBatchReceiptRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<AllocationEventReceiptRequest> receipts = new List<AllocationEventReceiptRequest>();


AllocationEventBatchReceiptRequest allocationEventBatchReceiptRequestInstance = new AllocationEventBatchReceiptRequest()
    .receipts(receipts);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)