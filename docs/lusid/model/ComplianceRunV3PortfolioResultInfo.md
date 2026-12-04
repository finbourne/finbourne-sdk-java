# com.finbourne.sdk.services.lusid.model.ComplianceRunV3PortfolioResultInfo
classname ComplianceRunV3PortfolioResultInfo
A saved V3 compliance run's result for one portfolio: the portfolio's outcome and the result of each rule  evaluated. It carries the run's type, schedule and evaluation datetimes so results can be searched without the run.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**runId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**runType** | **String** | Available values: Standard, Test. | [optional] [default to String]
**schedule** | **String** | Available values: PreTrade, PostTrade. | [optional] [default to String]
**evaluationEffectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**evaluationAsAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**instigatedAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**outcome** | **String** | Available values: Success, Warning, Failure, MissingData, Errored. | [optional] [default to String]
**errorReason** | **String** |  | [optional] [default to String]
**ruleResults** | [**List&lt;ComplianceRunV3PortfolioRuleResult&gt;**](ComplianceRunV3PortfolioRuleResult.md) |  | [optional] [default to List<ComplianceRunV3PortfolioRuleResult>]

```java
import com.finbourne.sdk.services.lusid.model.ComplianceRunV3PortfolioResultInfo;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId id = new ResourceId();
ResourceId runId = new ResourceId();
ResourceId portfolioId = new ResourceId();
@javax.annotation.Nullable String runType = "example runType";
@javax.annotation.Nullable String schedule = "example schedule";
OffsetDateTime evaluationEffectiveAt = OffsetDateTime.now();
OffsetDateTime evaluationAsAt = OffsetDateTime.now();
OffsetDateTime instigatedAt = OffsetDateTime.now();
@javax.annotation.Nullable String outcome = "example outcome";
@javax.annotation.Nullable String errorReason = "example errorReason";
@javax.annotation.Nullable List<ComplianceRunV3PortfolioRuleResult> ruleResults = new List<ComplianceRunV3PortfolioRuleResult>();


ComplianceRunV3PortfolioResultInfo complianceRunV3PortfolioResultInfoInstance = new ComplianceRunV3PortfolioResultInfo()
    .id(id)
    .runId(runId)
    .portfolioId(portfolioId)
    .runType(runType)
    .schedule(schedule)
    .evaluationEffectiveAt(evaluationEffectiveAt)
    .evaluationAsAt(evaluationAsAt)
    .instigatedAt(instigatedAt)
    .outcome(outcome)
    .errorReason(errorReason)
    .ruleResults(ruleResults);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)