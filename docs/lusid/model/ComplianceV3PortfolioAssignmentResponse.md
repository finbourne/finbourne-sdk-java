# com.finbourne.sdk.services.lusid.model.ComplianceV3PortfolioAssignmentResponse
classname ComplianceV3PortfolioAssignmentResponse
The V3 compliance rules attached to a portfolio.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**ruleIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [optional] [default to List<ResourceId>]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.lusid.model.ComplianceV3PortfolioAssignmentResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId portfolioId = new ResourceId();
@javax.annotation.Nullable List<ResourceId> ruleIds = new List<ResourceId>();
OffsetDateTime asAt = OffsetDateTime.now();


ComplianceV3PortfolioAssignmentResponse complianceV3PortfolioAssignmentResponseInstance = new ComplianceV3PortfolioAssignmentResponse()
    .portfolioId(portfolioId)
    .ruleIds(ruleIds)
    .asAt(asAt);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)