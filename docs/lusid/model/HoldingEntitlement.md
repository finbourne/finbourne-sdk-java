# com.finbourne.sdk.services.lusid.model.HoldingEntitlement
classname HoldingEntitlement
What one holding receives under a corporate action, in the client's own figures.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**holdingEntitlementId** | **String** | The unique identifier of the entitlement within the portfolio. It is included in the identifiers of the transactions the entitlement produces and must not contain &#39;-&#39; | [optional] [default to String]
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**holdingId** | **Long** | The id of the holding the entitlement is for, as the holdings endpoints report it | [optional] [default to Long]
**instrumentScope** | **String** | The scope of the holding&#39;s instrument | [optional] [default to String]
**instrumentId** | **String** | The LUSID instrument identifier of the holding&#39;s instrument | [optional] [default to String]
**exDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date the entitlement is booked at. Must be in UTC | [optional] [default to OffsetDateTime]
**paymentDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date the entitlement&#39;s transactions settle. Must be in UTC and not before the ex date | [optional] [default to OffsetDateTime]
**announcementDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date the corporate action was announced. Optional; must be in UTC and not after the ex date | [optional] [default to OffsetDateTime]
**recordDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date on which holders are recorded as entitled. Optional; must be in UTC and not after the payment date | [optional] [default to OffsetDateTime]
**description** | **String** | A description of the entitlement | [optional] [default to String]
**parentUnitsRetained** | **java.math.BigDecimal** | The units of the parent holding that the holder keeps. The remainder of the holding leaves the parent. Cannot be given with ParentUnitsDelivered | [optional] [default to java.math.BigDecimal]
**parentUnitsDelivered** | **java.math.BigDecimal** | The units of the parent holding that leave it. The alternative to ParentUnitsRetained. Where neither is given, no units leave the parent | [optional] [default to java.math.BigDecimal]
**parentCostAdjustment** | **java.math.BigDecimal** | A signed adjustment to the parent holding&#39;s cost, apportioned across its tax lots. Used where cost moves with no child position and no cash | [optional] [default to java.math.BigDecimal]
**parentLotSelection** | **String** | How the parent&#39;s units leave its tax lots when they are realised. ProRata takes units from every lot in proportion to its units. PortfolioSalesRule takes them by the portfolio&#39;s accounting method. A departure at book value is always pro rata. Where PortfolioSalesRule is given with a leg that realises at an amount and a relief of the parent&#39;s cost, through a carried cost fraction or a parent cost adjustment, no transactions are booked for a holding whose lots carry their cost at different rates to the portfolio currency. The default is ProRata | [optional] [default to String]
**childLotTreatment** | **String** | The tax lots of a position that carries the parent&#39;s cost, from a CarryCost or ReceiveAndSell leg. RetainLots gives one lot for each parent lot, with that lot&#39;s purchase date. NewLot gives one lot with the ex date as its purchase date. The default is RetainLots. A ParentLotSelection of PortfolioSalesRule requires NewLot | [optional] [default to String]
**capitalAdjustmentSpread** | **String** | How a return of capital and income reclassified as capital are spread across the parent&#39;s tax lots. ByCost spreads by each lot&#39;s cost, and ByUnits by each lot&#39;s units. The default is ByCost | [optional] [default to String]
**transactionProperties** | [**Map&lt;String, PerpetualProperty&gt;**](PerpetualProperty.md) | The transaction properties to set on every transaction the entitlement books, at most 100. Each must be in the Transaction domain. A value given here replaces the value the transaction template gives for the same property, and a leg&#39;s value replaces it on the transactions of that leg. A property that is a sub-holding key of the portfolio cannot be given | [optional] [default to Map<String, PerpetualProperty>]
**legs** | [**List&lt;EntitlementLeg&gt;**](EntitlementLeg.md) | The child positions and cash movements the corporate action produces for this holding, at most 100. May be empty where the entitlement only adjusts the parent&#39;s cost | [optional] [default to List<EntitlementLeg>]
**version** | [**Version**](Version.md) |  | [optional] [default to Version]
**href** | [**URI**](URI.md) | The uri for this version of this entitlement | [optional] [default to URI]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.sdk.services.lusid.model.HoldingEntitlement;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String holdingEntitlementId = "example holdingEntitlementId";
ResourceId portfolioId = new ResourceId();
Long holdingId = new Long("100.00");
@javax.annotation.Nullable String instrumentScope = "example instrumentScope";
@javax.annotation.Nullable String instrumentId = "example instrumentId";
OffsetDateTime exDate = OffsetDateTime.now();
OffsetDateTime paymentDate = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime announcementDate = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime recordDate = OffsetDateTime.now();
@javax.annotation.Nullable String description = "example description";
@javax.annotation.Nullable java.math.BigDecimal parentUnitsRetained = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal parentUnitsDelivered = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal parentCostAdjustment = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable String parentLotSelection = "example parentLotSelection";
@javax.annotation.Nullable String childLotTreatment = "example childLotTreatment";
@javax.annotation.Nullable String capitalAdjustmentSpread = "example capitalAdjustmentSpread";
@javax.annotation.Nullable Map<String, PerpetualProperty> transactionProperties = new Map<String, PerpetualProperty>();
@javax.annotation.Nullable List<EntitlementLeg> legs = new List<EntitlementLeg>();
Version version = new Version();
@javax.annotation.Nullable URI href = URI.create("http://example.com/href");
@javax.annotation.Nullable List<Link> links = new List<Link>();


HoldingEntitlement holdingEntitlementInstance = new HoldingEntitlement()
    .holdingEntitlementId(holdingEntitlementId)
    .portfolioId(portfolioId)
    .holdingId(holdingId)
    .instrumentScope(instrumentScope)
    .instrumentId(instrumentId)
    .exDate(exDate)
    .paymentDate(paymentDate)
    .announcementDate(announcementDate)
    .recordDate(recordDate)
    .description(description)
    .parentUnitsRetained(parentUnitsRetained)
    .parentUnitsDelivered(parentUnitsDelivered)
    .parentCostAdjustment(parentCostAdjustment)
    .parentLotSelection(parentLotSelection)
    .childLotTreatment(childLotTreatment)
    .capitalAdjustmentSpread(capitalAdjustmentSpread)
    .transactionProperties(transactionProperties)
    .legs(legs)
    .version(version)
    .href(href)
    .links(links);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)