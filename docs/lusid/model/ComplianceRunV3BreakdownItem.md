# com.finbourne.sdk.services.lusid.model.ComplianceRunV3BreakdownItem
classname ComplianceRunV3BreakdownItem
An item that went into a group of a V3 compliance rule breakdown.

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
**counted** | **Boolean** |  | [optional] [default to Boolean]
**notCountedBy** | **String** | Available values: MeasureFilter, MissingData, OtherLeg. | [optional] [default to String]
**contribution** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**shareOfGroup** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**shareOfDenominator** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**denominatorContribution** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**decisive** | **Boolean** |  | [optional] [default to Boolean]
**reason** | **String** |  | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.ComplianceRunV3BreakdownItem;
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
Boolean counted = true;
@javax.annotation.Nullable String notCountedBy = "example notCountedBy";
@javax.annotation.Nullable java.math.BigDecimal contribution = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal shareOfGroup = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal shareOfDenominator = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal denominatorContribution = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable Boolean decisive = true;
@javax.annotation.Nullable String reason = "example reason";


ComplianceRunV3BreakdownItem complianceRunV3BreakdownItemInstance = new ComplianceRunV3BreakdownItem()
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
    .counted(counted)
    .notCountedBy(notCountedBy)
    .contribution(contribution)
    .shareOfGroup(shareOfGroup)
    .shareOfDenominator(shareOfDenominator)
    .denominatorContribution(denominatorContribution)
    .decisive(decisive)
    .reason(reason);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)