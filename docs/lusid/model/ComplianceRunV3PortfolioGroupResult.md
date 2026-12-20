# com.finbourne.sdk.services.lusid.model.ComplianceRunV3PortfolioGroupResult
classname ComplianceRunV3PortfolioGroupResult
One group of a rule that did not succeed within a saved portfolio result.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**groupKey** | **String** |  | [optional] [default to String]
**outcome** | **String** | Available values: Success, Warning, Failure, MissingData, Errored. | [optional] [default to String]
**description** | **String** |  | [optional] [default to String]
**orderIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [optional] [default to List<ResourceId>]
**missingData** | [**List&lt;ComplianceRunV3MissingDataItem&gt;**](ComplianceRunV3MissingDataItem.md) |  | [optional] [default to List<ComplianceRunV3MissingDataItem>]
**missingDataCount** | **Integer** |  | [optional] [default to Integer]
**breachedLimitLevels** | **List&lt;String&gt;** |  | [optional] [default to List<String>]

```java
import com.finbourne.sdk.services.lusid.model.ComplianceRunV3PortfolioGroupResult;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String groupKey = "example groupKey";
@javax.annotation.Nullable String outcome = "example outcome";
@javax.annotation.Nullable String description = "example description";
@javax.annotation.Nullable List<ResourceId> orderIds = new List<ResourceId>();
@javax.annotation.Nullable List<ComplianceRunV3MissingDataItem> missingData = new List<ComplianceRunV3MissingDataItem>();
Integer missingDataCount = new Integer("100.00");
@javax.annotation.Nullable List<String> breachedLimitLevels = new List<String>();


ComplianceRunV3PortfolioGroupResult complianceRunV3PortfolioGroupResultInstance = new ComplianceRunV3PortfolioGroupResult()
    .groupKey(groupKey)
    .outcome(outcome)
    .description(description)
    .orderIds(orderIds)
    .missingData(missingData)
    .missingDataCount(missingDataCount)
    .breachedLimitLevels(breachedLimitLevels);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)