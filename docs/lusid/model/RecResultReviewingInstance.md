# com.finbourne.sdk.services.lusid.model.RecResultReviewingInstance
classname RecResultReviewingInstance
The instance whose review a result is in, or was last in: the instance in review.adoptedBy when the result is adopted, otherwise the result's own instance.  Always populated. It does not change when that instance locks.  List everything in an instance's review, its own results and those it adopted, by review.reviewingInstance.instanceId.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instanceId** | [**RecInstanceId**](RecInstanceId.md) |  | [default to RecInstanceId]
**asAtInstantiated** | [**OffsetDateTime**](OffsetDateTime.md) | The asAtInstantiated of that instance. Filterable and sortable. | [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.lusid.model.RecResultReviewingInstance;
import java.util.*;
import java.lang.System;
import java.net.URI;

RecInstanceId instanceId = new RecInstanceId();
OffsetDateTime asAtInstantiated = OffsetDateTime.now();


RecResultReviewingInstance recResultReviewingInstanceInstance = new RecResultReviewingInstance()
    .instanceId(instanceId)
    .asAtInstantiated(asAtInstantiated);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)