# com.finbourne.sdk.services.lusid.model.ComplianceRuleGroupV3Response
classname ComplianceRuleGroupV3Response
A standalone V3 compliance rule group as returned by the API: its identity, name, description and version.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**name** | **String** |  | [optional] [default to String]
**description** | **String** |  | [optional] [default to String]
**version** | [**Version**](Version.md) |  | [optional] [default to Version]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.sdk.services.lusid.model.ComplianceRuleGroupV3Response;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId id = new ResourceId();
@javax.annotation.Nullable String name = "example name";
@javax.annotation.Nullable String description = "example description";
Version version = new Version();
@javax.annotation.Nullable List<Link> links = new List<Link>();


ComplianceRuleGroupV3Response complianceRuleGroupV3ResponseInstance = new ComplianceRuleGroupV3Response()
    .id(id)
    .name(name)
    .description(description)
    .version(version)
    .links(links);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)