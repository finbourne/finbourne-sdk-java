# com.finbourne.sdk.services.lusid.model.ComplianceRunV3BreakdownExcludedItem
classname ComplianceRunV3BreakdownExcludedItem
An item a V3 compliance rule saw but left out before grouping.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **String** | Available values: Holding, Order. | [optional] [default to String]
**instrumentId** | **String** |  | [optional] [default to String]
**holdingId** | **String** |  | [optional] [default to String]
**orderId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**holdingType** | **String** |  | [optional] [default to String]
**instrumentType** | **String** |  | [optional] [default to String]
**properties** | **Map&lt;String, Object&gt;** |  | [optional] [default to Map<String, Object>]
**pvInReportCcy** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**exposureInReportCcy** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**units** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**excludedBy** | **String** | Available values: Filter, AdvancedFilter, NoGroupValue, MissingData. | [optional] [default to String]
**reason** | **String** |  | [optional] [default to String]
**denominatorContribution** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**advancedFilterGroup** | [**ComplianceRunV3BreakdownAdvancedFilterGroup**](ComplianceRunV3BreakdownAdvancedFilterGroup.md) |  | [optional] [default to ComplianceRunV3BreakdownAdvancedFilterGroup]

```java
import com.finbourne.sdk.services.lusid.model.ComplianceRunV3BreakdownExcludedItem;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String type = "example type";
@javax.annotation.Nullable String instrumentId = "example instrumentId";
@javax.annotation.Nullable String holdingId = "example holdingId";
ResourceId orderId = new ResourceId();
@javax.annotation.Nullable String holdingType = "example holdingType";
@javax.annotation.Nullable String instrumentType = "example instrumentType";
@javax.annotation.Nullable Map<String, Object> properties = new Map<String, Object>();
@javax.annotation.Nullable java.math.BigDecimal pvInReportCcy = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal exposureInReportCcy = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal units = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable String excludedBy = "example excludedBy";
@javax.annotation.Nullable String reason = "example reason";
@javax.annotation.Nullable java.math.BigDecimal denominatorContribution = new java.math.BigDecimal("100.00");
ComplianceRunV3BreakdownAdvancedFilterGroup advancedFilterGroup = new ComplianceRunV3BreakdownAdvancedFilterGroup();


ComplianceRunV3BreakdownExcludedItem complianceRunV3BreakdownExcludedItemInstance = new ComplianceRunV3BreakdownExcludedItem()
    .type(type)
    .instrumentId(instrumentId)
    .holdingId(holdingId)
    .orderId(orderId)
    .holdingType(holdingType)
    .instrumentType(instrumentType)
    .properties(properties)
    .pvInReportCcy(pvInReportCcy)
    .exposureInReportCcy(exposureInReportCcy)
    .units(units)
    .excludedBy(excludedBy)
    .reason(reason)
    .denominatorContribution(denominatorContribution)
    .advancedFilterGroup(advancedFilterGroup);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)