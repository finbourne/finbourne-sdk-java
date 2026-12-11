# com.finbourne.sdk.services.lusid.model.ComplianceRunV3PortfolioRuleResult
classname ComplianceRunV3PortfolioRuleResult
One rule's result within a saved portfolio result.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ruleId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**errorReason** | **String** |  | [optional] [default to String]
**successfulGroupCount** | **Integer** |  | [optional] [default to Integer]
**description** | **String** |  | [optional] [default to String]
**groupResults** | [**List&lt;ComplianceRunV3PortfolioGroupResult&gt;**](ComplianceRunV3PortfolioGroupResult.md) |  | [optional] [default to List<ComplianceRunV3PortfolioGroupResult>]
**attachedDirectly** | **Boolean** |  | [optional] [default to Boolean]

```java
import com.finbourne.sdk.services.lusid.model.ComplianceRunV3PortfolioRuleResult;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId ruleId = new ResourceId();
@javax.annotation.Nullable String errorReason = "example errorReason";
Integer successfulGroupCount = new Integer("100.00");
@javax.annotation.Nullable String description = "example description";
@javax.annotation.Nullable List<ComplianceRunV3PortfolioGroupResult> groupResults = new List<ComplianceRunV3PortfolioGroupResult>();
Boolean attachedDirectly = true;


ComplianceRunV3PortfolioRuleResult complianceRunV3PortfolioRuleResultInstance = new ComplianceRunV3PortfolioRuleResult()
    .ruleId(ruleId)
    .errorReason(errorReason)
    .successfulGroupCount(successfulGroupCount)
    .description(description)
    .groupResults(groupResults)
    .attachedDirectly(attachedDirectly);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)