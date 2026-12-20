# com.finbourne.sdk.services.lusid.model.ComplianceRunV3RuleBreakdown
classname ComplianceRunV3RuleBreakdown
What one V3 compliance rule did for one portfolio in one run: every group it made with its figures and limits, every  item in each group and what it contributed, and every item it left out and why.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**runId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**ruleId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**effectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**schedule** | **String** | Available values: PreTrade, PostTrade. | [optional] [default to String]
**instigatedAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**completedAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**subject** | **String** | Available values: Holdings, Orders. | [optional] [default to String]
**outcome** | **String** | Available values: Success, Warning, Failure, MissingData, Errored. | [optional] [default to String]
**description** | **String** |  | [optional] [default to String]
**unit** | **String** | Available values: Absolute, Percentage. | [optional] [default to String]
**portfolioDenominator** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**denominatorProperty** | **String** |  | [optional] [default to String]
**denominatorDescription** | **String** |  | [optional] [default to String]
**missingData** | **List&lt;String&gt;** |  | [optional] [default to List<String>]
**affectedOrders** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [optional] [default to List<ResourceId>]
**reportCurrency** | **String** |  | [optional] [default to String]
**groups** | [**List&lt;ComplianceRunV3BreakdownGroup&gt;**](ComplianceRunV3BreakdownGroup.md) |  | [optional] [default to List<ComplianceRunV3BreakdownGroup>]
**advancedFilterGroups** | [**List&lt;ComplianceRunV3BreakdownAdvancedFilterGroup&gt;**](ComplianceRunV3BreakdownAdvancedFilterGroup.md) |  | [optional] [default to List<ComplianceRunV3BreakdownAdvancedFilterGroup>]
**excludedItems** | [**List&lt;ComplianceRunV3BreakdownExcludedItem&gt;**](ComplianceRunV3BreakdownExcludedItem.md) |  | [optional] [default to List<ComplianceRunV3BreakdownExcludedItem>]

```java
import com.finbourne.sdk.services.lusid.model.ComplianceRunV3RuleBreakdown;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId runId = new ResourceId();
ResourceId portfolioId = new ResourceId();
ResourceId ruleId = new ResourceId();
OffsetDateTime effectiveAt = OffsetDateTime.now();
OffsetDateTime asAt = OffsetDateTime.now();
@javax.annotation.Nullable String schedule = "example schedule";
OffsetDateTime instigatedAt = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime completedAt = OffsetDateTime.now();
@javax.annotation.Nullable String subject = "example subject";
@javax.annotation.Nullable String outcome = "example outcome";
@javax.annotation.Nullable String description = "example description";
@javax.annotation.Nullable String unit = "example unit";
@javax.annotation.Nullable java.math.BigDecimal portfolioDenominator = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable String denominatorProperty = "example denominatorProperty";
@javax.annotation.Nullable String denominatorDescription = "example denominatorDescription";
@javax.annotation.Nullable List<String> missingData = new List<String>();
@javax.annotation.Nullable List<ResourceId> affectedOrders = new List<ResourceId>();
@javax.annotation.Nullable String reportCurrency = "example reportCurrency";
@javax.annotation.Nullable List<ComplianceRunV3BreakdownGroup> groups = new List<ComplianceRunV3BreakdownGroup>();
@javax.annotation.Nullable List<ComplianceRunV3BreakdownAdvancedFilterGroup> advancedFilterGroups = new List<ComplianceRunV3BreakdownAdvancedFilterGroup>();
@javax.annotation.Nullable List<ComplianceRunV3BreakdownExcludedItem> excludedItems = new List<ComplianceRunV3BreakdownExcludedItem>();


ComplianceRunV3RuleBreakdown complianceRunV3RuleBreakdownInstance = new ComplianceRunV3RuleBreakdown()
    .runId(runId)
    .portfolioId(portfolioId)
    .ruleId(ruleId)
    .effectiveAt(effectiveAt)
    .asAt(asAt)
    .schedule(schedule)
    .instigatedAt(instigatedAt)
    .completedAt(completedAt)
    .subject(subject)
    .outcome(outcome)
    .description(description)
    .unit(unit)
    .portfolioDenominator(portfolioDenominator)
    .denominatorProperty(denominatorProperty)
    .denominatorDescription(denominatorDescription)
    .missingData(missingData)
    .affectedOrders(affectedOrders)
    .reportCurrency(reportCurrency)
    .groups(groups)
    .advancedFilterGroups(advancedFilterGroups)
    .excludedItems(excludedItems);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)