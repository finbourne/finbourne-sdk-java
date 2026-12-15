# com.finbourne.sdk.services.lusid.model.RecResultAdoptedBy
classname RecResultAdoptedBy
The later instance that has taken over the review of an open exception, and its latest run that holds it.  List an instance's adopted results by review.adoptedBy.instanceId. Test for an adopter with exists or not exists.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instanceId** | [**RecInstanceId**](RecInstanceId.md) |  | [default to RecInstanceId]
**asAtInstantiated** | [**OffsetDateTime**](OffsetDateTime.md) | The asAtInstantiated of the instance that adopted the result. Filterable and sortable. A null sorts last in either direction. | [default to OffsetDateTime]
**runNumber** | **Integer** | The latest run of the adopting instance that holds the result. Filterable and sortable. A null sorts last in either direction. | [default to Integer]
**runAsAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt of that run. Filterable and sortable. A null sorts last in either direction. | [default to OffsetDateTime]
**carriedForwardDuration** | **String** | runAsAt minus this result&#39;s own runAsAt, as an ISO 8601 duration. Added to streak.openStreak.age, it gives how long the exception has been outstanding. Filterable against ISO 8601 durations, such as gt P2D, and sortable. A null sorts last in either direction. | [default to String]

```java
import com.finbourne.sdk.services.lusid.model.RecResultAdoptedBy;
import java.util.*;
import java.lang.System;
import java.net.URI;

RecInstanceId instanceId = new RecInstanceId();
OffsetDateTime asAtInstantiated = OffsetDateTime.now();
Integer runNumber = new Integer("100.00");
OffsetDateTime runAsAt = OffsetDateTime.now();
String carriedForwardDuration = "example carriedForwardDuration";


RecResultAdoptedBy recResultAdoptedByInstance = new RecResultAdoptedBy()
    .instanceId(instanceId)
    .asAtInstantiated(asAtInstantiated)
    .runNumber(runNumber)
    .runAsAt(runAsAt)
    .carriedForwardDuration(carriedForwardDuration);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)