# com.finbourne.sdk.services.lusid.model.UpsertComplianceRuleGroupV3Request
classname UpsertComplianceRuleGroupV3Request
A request to create or update a standalone V3 compliance rule group.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**name** | **String** |  | [optional] [default to String]
**description** | **String** |  | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.UpsertComplianceRuleGroupV3Request;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId id = new ResourceId();
@javax.annotation.Nullable String name = "example name";
@javax.annotation.Nullable String description = "example description";


UpsertComplianceRuleGroupV3Request upsertComplianceRuleGroupV3RequestInstance = new UpsertComplianceRuleGroupV3Request()
    .id(id)
    .name(name)
    .description(description);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)