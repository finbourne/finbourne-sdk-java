# com.finbourne.sdk.services.lusid.model.RunComplianceV3Request
classname RunComplianceV3Request
A request to run one or more V3 compliance rules against one or more individual portfolios, valuing  holdings with the supplied recipe. Each portfolio is evaluated on its own. The pre-trade variant  additionally includes each portfolio's live order flow.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ruleIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [default to List<ResourceId>]
**portfolioIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [default to List<ResourceId>]
**recipeId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**evaluationEffectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**evaluationAsAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.lusid.model.RunComplianceV3Request;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<ResourceId> ruleIds = new List<ResourceId>();
List<ResourceId> portfolioIds = new List<ResourceId>();
ResourceId recipeId = new ResourceId();
@javax.annotation.Nullable OffsetDateTime evaluationEffectiveAt = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime evaluationAsAt = OffsetDateTime.now();


RunComplianceV3Request runComplianceV3RequestInstance = new RunComplianceV3Request()
    .ruleIds(ruleIds)
    .portfolioIds(portfolioIds)
    .recipeId(recipeId)
    .evaluationEffectiveAt(evaluationEffectiveAt)
    .evaluationAsAt(evaluationAsAt);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)