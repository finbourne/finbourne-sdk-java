# com.finbourne.sdk.services.lusid.model.CloseComplianceBreachesV3Request
classname CloseComplianceBreachesV3Request
Closes several compliance breaches, reporting the ones that could not be closed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ids** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [default to List<ResourceId>]
**reason** | **String** |  | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.CloseComplianceBreachesV3Request;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<ResourceId> ids = new List<ResourceId>();
@javax.annotation.Nullable String reason = "example reason";


CloseComplianceBreachesV3Request closeComplianceBreachesV3RequestInstance = new CloseComplianceBreachesV3Request()
    .ids(ids)
    .reason(reason);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)