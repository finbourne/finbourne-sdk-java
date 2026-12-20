# com.finbourne.sdk.services.lusid.model.RecLinkedResultInstance
classname RecLinkedResultInstance
The home instance of a linked result, with its asAtInstantiated.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instanceId** | [**RecInstanceId**](RecInstanceId.md) |  | [default to RecInstanceId]
**asAtInstantiated** | [**OffsetDateTime**](OffsetDateTime.md) | The asAtInstantiated of the linked result&#39;s home instance, so the instance can be labelled without a lookup. | [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.lusid.model.RecLinkedResultInstance;
import java.util.*;
import java.lang.System;
import java.net.URI;

RecInstanceId instanceId = new RecInstanceId();
OffsetDateTime asAtInstantiated = OffsetDateTime.now();


RecLinkedResultInstance recLinkedResultInstanceInstance = new RecLinkedResultInstance()
    .instanceId(instanceId)
    .asAtInstantiated(asAtInstantiated);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)