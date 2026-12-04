# com.finbourne.sdk.services.lusid.model.ComplianceRunV3Info
classname ComplianceRunV3Info
A saved V3 compliance run: what it was asked to evaluate, where it is in its lifecycle, and the outcome of each  portfolio whose result has been saved.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**runType** | **String** | Available values: Standard, Test. | [optional] [default to String]
**schedule** | **String** | Available values: PreTrade, PostTrade. | [optional] [default to String]
**portfolioIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [optional] [default to List<ResourceId>]
**ruleIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [optional] [default to List<ResourceId>]
**ruleGroupIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [optional] [default to List<ResourceId>]
**evaluationEffectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**evaluationAsAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**defaultRecipeId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**instigatedAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**instigatedBy** | **String** |  | [optional] [default to String]
**completedAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**status** | **String** | Available values: Pending, Running, Completed, Errored, Incomplete. | [optional] [default to String]
**statusReason** | **String** |  | [optional] [default to String]
**portfolioOutcomes** | [**List&lt;ComplianceRunV3PortfolioOutcome&gt;**](ComplianceRunV3PortfolioOutcome.md) |  | [optional] [default to List<ComplianceRunV3PortfolioOutcome>]

```java
import com.finbourne.sdk.services.lusid.model.ComplianceRunV3Info;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId id = new ResourceId();
@javax.annotation.Nullable String runType = "example runType";
@javax.annotation.Nullable String schedule = "example schedule";
@javax.annotation.Nullable List<ResourceId> portfolioIds = new List<ResourceId>();
@javax.annotation.Nullable List<ResourceId> ruleIds = new List<ResourceId>();
@javax.annotation.Nullable List<ResourceId> ruleGroupIds = new List<ResourceId>();
OffsetDateTime evaluationEffectiveAt = OffsetDateTime.now();
OffsetDateTime evaluationAsAt = OffsetDateTime.now();
ResourceId defaultRecipeId = new ResourceId();
OffsetDateTime instigatedAt = OffsetDateTime.now();
@javax.annotation.Nullable String instigatedBy = "example instigatedBy";
@javax.annotation.Nullable OffsetDateTime completedAt = OffsetDateTime.now();
@javax.annotation.Nullable String status = "example status";
@javax.annotation.Nullable String statusReason = "example statusReason";
@javax.annotation.Nullable List<ComplianceRunV3PortfolioOutcome> portfolioOutcomes = new List<ComplianceRunV3PortfolioOutcome>();


ComplianceRunV3Info complianceRunV3InfoInstance = new ComplianceRunV3Info()
    .id(id)
    .runType(runType)
    .schedule(schedule)
    .portfolioIds(portfolioIds)
    .ruleIds(ruleIds)
    .ruleGroupIds(ruleGroupIds)
    .evaluationEffectiveAt(evaluationEffectiveAt)
    .evaluationAsAt(evaluationAsAt)
    .defaultRecipeId(defaultRecipeId)
    .instigatedAt(instigatedAt)
    .instigatedBy(instigatedBy)
    .completedAt(completedAt)
    .status(status)
    .statusReason(statusReason)
    .portfolioOutcomes(portfolioOutcomes);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)