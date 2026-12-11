# com.finbourne.sdk.services.lusid.model.RecInstanceNextAbsent
classname RecInstanceNextAbsent
The first later instance whose latest run did not produce an exception, and that run.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instanceId** | [**RecInstanceId**](RecInstanceId.md) |  | [default to RecInstanceId]
**runNumber** | **Integer** | The run of that instance that did not produce the exception. | [default to Integer]
**runAsAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt datetime of that run, which is when the engine found that the exception was not produced. Filterable. | [default to OffsetDateTime]
**datesReconciled** | [**RecDatesReconciled**](RecDatesReconciled.md) |  | [default to RecDatesReconciled]

```java
import com.finbourne.sdk.services.lusid.model.RecInstanceNextAbsent;
import java.util.*;
import java.lang.System;
import java.net.URI;

RecInstanceId instanceId = new RecInstanceId();
Integer runNumber = new Integer("100.00");
OffsetDateTime runAsAt = OffsetDateTime.now();
RecDatesReconciled datesReconciled = new RecDatesReconciled();


RecInstanceNextAbsent recInstanceNextAbsentInstance = new RecInstanceNextAbsent()
    .instanceId(instanceId)
    .runNumber(runNumber)
    .runAsAt(runAsAt)
    .datesReconciled(datesReconciled);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)