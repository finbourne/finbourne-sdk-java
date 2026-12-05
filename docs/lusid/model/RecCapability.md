# com.finbourne.sdk.services.lusid.model.RecCapability
classname RecCapability
One operation that the calling user can try on a rec entity, with each of its two gates reported separately.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**permittedByStatus** | **Boolean** | True if the state of the rec permits the operation. The state can change before the caller tries the operation. | [default to Boolean]
**permittedByEntitlement** | **Boolean** | True if the calling user holds the entitlement action for the operation. | [default to Boolean]

```java
import com.finbourne.sdk.services.lusid.model.RecCapability;
import java.util.*;
import java.lang.System;
import java.net.URI;

Boolean permittedByStatus = true;
Boolean permittedByEntitlement = true;


RecCapability recCapabilityInstance = new RecCapability()
    .permittedByStatus(permittedByStatus)
    .permittedByEntitlement(permittedByEntitlement);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)