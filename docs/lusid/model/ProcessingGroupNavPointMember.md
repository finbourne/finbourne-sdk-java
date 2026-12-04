# com.finbourne.sdk.services.lusid.model.ProcessingGroupNavPointMember
classname ProcessingGroupNavPointMember
A member due at a NAV point: a fund and the code of one of its NAV types.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fundId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**navTypeCode** | **String** | The code of the fund&#39;s NAV type the member runs, always a concrete code. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.ProcessingGroupNavPointMember;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId fundId = new ResourceId();
@javax.annotation.Nullable String navTypeCode = "example navTypeCode";


ProcessingGroupNavPointMember processingGroupNavPointMemberInstance = new ProcessingGroupNavPointMember()
    .fundId(fundId)
    .navTypeCode(navTypeCode);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)