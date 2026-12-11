# com.finbourne.sdk.services.lusid.model.SetComplianceV3PortfolioAssignmentRequest
classname SetComplianceV3PortfolioAssignmentRequest
The V3 compliance rules to attach to a portfolio, replacing those attached to it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ruleIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [default to List<ResourceId>]

```java
import com.finbourne.sdk.services.lusid.model.SetComplianceV3PortfolioAssignmentRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<ResourceId> ruleIds = new List<ResourceId>();


SetComplianceV3PortfolioAssignmentRequest setComplianceV3PortfolioAssignmentRequestInstance = new SetComplianceV3PortfolioAssignmentRequest()
    .ruleIds(ruleIds);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)