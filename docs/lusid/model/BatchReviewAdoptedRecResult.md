# com.finbourne.sdk.services.lusid.model.BatchReviewAdoptedRecResult
classname BatchReviewAdoptedRecResult
A result of an earlier instance that the batch item's instance has adopted, named by its id in its home instance.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recResultId** | **String** | The result&#39;s id within its home instance, e.g. &#39;Holding-break-3&#39;. | [default to String]
**instanceId** | [**RecInstanceId**](RecInstanceId.md) |  | [default to RecInstanceId]

```java
import com.finbourne.sdk.services.lusid.model.BatchReviewAdoptedRecResult;
import java.util.*;
import java.lang.System;
import java.net.URI;

String recResultId = "example recResultId";
RecInstanceId instanceId = new RecInstanceId();


BatchReviewAdoptedRecResult batchReviewAdoptedRecResultInstance = new BatchReviewAdoptedRecResult()
    .recResultId(recResultId)
    .instanceId(instanceId);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)