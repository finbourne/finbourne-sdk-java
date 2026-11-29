# com.finbourne.sdk.services.lusid.model.DilutionOfNavMeasurement
classname DilutionOfNavMeasurement
How the dilution of NAV a net cashflow causes was measured for a DilutionOfNav swing trigger or tier basis.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**side** | **String** | The side the net cashflow trades at: Offer for a net inflow, Bid for a net outflow. | [default to String]
**struckNav** | **java.math.BigDecimal** | The fund&#39;s NAV as struck, the sum of its share classes&#39; NAVs in the fund currency. The spread is measured from it. | [optional] [default to java.math.BigDecimal]
**sideNavIncNdc** | **java.math.BigDecimal** | The fund&#39;s NAV at that side including notional dealing costs, in the fund currency, built from the market values and dealing costs the strike summed over its holdings. Absent when it could not be priced or the NAV type&#39;s valuation recipe does not publish it. | [optional] [default to java.math.BigDecimal]
**spreadToSidePct** | **java.math.BigDecimal** | The spread from the struck NAV to the side as a percentage of the side: |side - struck| / side x 100. Absent when the side could not be priced. | [optional] [default to java.math.BigDecimal]
**previousNav** | **java.math.BigDecimal** | The previous valuation point&#39;s NAV the dilution is a percentage of. Absent when there is none. | [optional] [default to java.math.BigDecimal]
**measure** | **java.math.BigDecimal** | The dilution of NAV: the net cashflow&#39;s magnitude times the spread to the side, as a percentage of the previous NAV. Absent when it could not be measured. | [optional] [default to java.math.BigDecimal]
**withheld** | **Boolean** | Whether the swing decision was withheld because the side could not be priced. A withheld decision blocks finalisation until a pricingMethodologyOverride is submitted. | [default to Boolean]
**note** | **String** | Why the dilution could not be measured. Absent when it was. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.DilutionOfNavMeasurement;
import java.util.*;
import java.lang.System;
import java.net.URI;

String side = "example side";
@javax.annotation.Nullable java.math.BigDecimal struckNav = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal sideNavIncNdc = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal spreadToSidePct = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal previousNav = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal measure = new java.math.BigDecimal("100.00");
Boolean withheld = true;
@javax.annotation.Nullable String note = "example note";


DilutionOfNavMeasurement dilutionOfNavMeasurementInstance = new DilutionOfNavMeasurement()
    .side(side)
    .struckNav(struckNav)
    .sideNavIncNdc(sideNavIncNdc)
    .spreadToSidePct(spreadToSidePct)
    .previousNav(previousNav)
    .measure(measure)
    .withheld(withheld)
    .note(note);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)