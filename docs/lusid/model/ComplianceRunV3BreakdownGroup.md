# com.finbourne.sdk.services.lusid.model.ComplianceRunV3BreakdownGroup
classname ComplianceRunV3BreakdownGroup
One group of a V3 compliance rule breakdown, its figures, its limits and its items.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**groupKey** | **String** |  | [optional] [default to String]
**group** | **Map&lt;String, String&gt;** |  | [optional] [default to Map<String, String>]
**outcome** | **String** | Available values: Success, Warning, Failure, MissingData, Errored. | [optional] [default to String]
**description** | **String** |  | [optional] [default to String]
**value** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**numerator** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**denominator** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**limits** | [**List&lt;ComplianceRunV3BreakdownLimit&gt;**](ComplianceRunV3BreakdownLimit.md) |  | [optional] [default to List<ComplianceRunV3BreakdownLimit>]
**missingData** | **List&lt;String&gt;** |  | [optional] [default to List<String>]
**items** | [**List&lt;ComplianceRunV3BreakdownItem&gt;**](ComplianceRunV3BreakdownItem.md) |  | [optional] [default to List<ComplianceRunV3BreakdownItem>]

```java
import com.finbourne.sdk.services.lusid.model.ComplianceRunV3BreakdownGroup;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String groupKey = "example groupKey";
@javax.annotation.Nullable Map<String, String> group = new Map<String, String>();
@javax.annotation.Nullable String outcome = "example outcome";
@javax.annotation.Nullable String description = "example description";
@javax.annotation.Nullable java.math.BigDecimal value = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal numerator = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal denominator = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable List<ComplianceRunV3BreakdownLimit> limits = new List<ComplianceRunV3BreakdownLimit>();
@javax.annotation.Nullable List<String> missingData = new List<String>();
@javax.annotation.Nullable List<ComplianceRunV3BreakdownItem> items = new List<ComplianceRunV3BreakdownItem>();


ComplianceRunV3BreakdownGroup complianceRunV3BreakdownGroupInstance = new ComplianceRunV3BreakdownGroup()
    .groupKey(groupKey)
    .group(group)
    .outcome(outcome)
    .description(description)
    .value(value)
    .numerator(numerator)
    .denominator(denominator)
    .limits(limits)
    .missingData(missingData)
    .items(items);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)