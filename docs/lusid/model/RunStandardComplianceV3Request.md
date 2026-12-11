# com.finbourne.sdk.services.lusid.model.RunStandardComplianceV3Request
classname RunStandardComplianceV3Request
A request for a Standard run: each of the given portfolios evaluated on its own against the V3 compliance rules  attached to it, valuing holdings with the supplied recipe, and each portfolio's result saved. A PreTrade run also  includes each portfolio's live order flow.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolioIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [default to List<ResourceId>]
**recipeId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**evaluationEffectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**evaluationAsAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**schedule** | **String** | Available values: PreTrade, PostTrade. | [default to String]
**runScope** | **String** |  | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.RunStandardComplianceV3Request;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<ResourceId> portfolioIds = new List<ResourceId>();
ResourceId recipeId = new ResourceId();
@javax.annotation.Nullable OffsetDateTime evaluationEffectiveAt = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime evaluationAsAt = OffsetDateTime.now();
String schedule = "example schedule";
@javax.annotation.Nullable String runScope = "example runScope";


RunStandardComplianceV3Request runStandardComplianceV3RequestInstance = new RunStandardComplianceV3Request()
    .portfolioIds(portfolioIds)
    .recipeId(recipeId)
    .evaluationEffectiveAt(evaluationEffectiveAt)
    .evaluationAsAt(evaluationAsAt)
    .schedule(schedule)
    .runScope(runScope);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)