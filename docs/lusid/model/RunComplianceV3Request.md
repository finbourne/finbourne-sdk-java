# com.finbourne.sdk.services.lusid.model.RunComplianceV3Request
classname RunComplianceV3Request
A request for a Test run: the given V3 compliance rules evaluated against each of the given portfolios on its own,  valuing holdings with the supplied recipe, and each portfolio's result saved. A PreTrade run also includes each  portfolio's live order flow.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ruleIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [default to List<ResourceId>]
**portfolioIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [default to List<ResourceId>]
**recipeId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**evaluationEffectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**evaluationAsAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**schedule** | **String** | Available values: PreTrade, PostTrade. | [default to String]
**runScope** | **String** |  | [optional] [default to String]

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
String schedule = "example schedule";
@javax.annotation.Nullable String runScope = "example runScope";


RunComplianceV3Request runComplianceV3RequestInstance = new RunComplianceV3Request()
    .ruleIds(ruleIds)
    .portfolioIds(portfolioIds)
    .recipeId(recipeId)
    .evaluationEffectiveAt(evaluationEffectiveAt)
    .evaluationAsAt(evaluationAsAt)
    .schedule(schedule)
    .runScope(runScope);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)