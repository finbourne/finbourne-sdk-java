# com.finbourne.sdk.services.lusid.model.BondCurveData
classname BondCurveData
A curve defined by a list of bonds, each with its price stated on the curve. LUSID fits one smooth curve to  them: by default a spline on the instantaneous forward rate with a penalty on its curvature.  A bond is named by its identifiers, and its definition is then read from the instrument master when the  curve is built, or it is given as a full definition. Prices, and bids and asks where they are known, are  always stated on the curve and never read from the quote store.  The fitted curve can be used wherever a discount or projection curve is used. It is always fitted to the  quote of each bond, whatever the pricing basis of the valuation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**marketDataType** | **String** | Available values: DiscountFactorCurveData, EquityVolSurfaceData, FxVolSurfaceData, IrVolCubeData, OpaqueMarketData, YieldCurveData, FxForwardCurveData, FxForwardPipsCurveData, FxForwardTenorCurveData, FxForwardTenorPipsCurveData, FxForwardCurveByQuoteReference, CreditSpreadCurveData, EquityCurveByPricesData, ConstantVolatilitySurface, InflationCurveData, SpreadCurveData, BondCurveData. | [default to String]
**baseDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date the curve is for. Discount factors read from the curve are from this date. | [default to OffsetDateTime]
**settlementDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date the prices settle on. Optional: the base date when omitted. It must not be before the base date.  It is where the fitted curve starts: its discount factor is 1 there, each quote is turned into a dirty price  on it (a clean price has the accrued interest of this date added), and each bond&#39;s cash flows after it are  discounted to it. The days from the base date to the settlement date are covered by carrying the fitted  curve back over them, so a value on the base date is the value on the settlement date carried back. | [optional] [default to OffsetDateTime]
**domCcy** | **String** | The currency of the bonds and of the curve. | [default to String]
**instrumentScopes** | **List&lt;String&gt;** | The instrument scopes in which a bond named by identifiers is looked up, as on a portfolio. The scopes  are searched in order and the default scope is searched last. When omitted or empty, only the default  scope is searched. | [optional] [default to List<String>]
**constituents** | [**List&lt;BondCurveConstituent&gt;**](BondCurveConstituent.md) | The bonds the curve is fitted to. If any of them cannot be resolved or priced, the curve fails as a whole:  no bond is left out to let the rest of the curve build. | [default to List<BondCurveConstituent>]
**lineage** | **String** | Description of the complex market data&#39;s lineage e.g. &#39;FundAccountant_GreenQuality&#39;. | [optional] [default to String]
**marketDataOptions** | [**MarketDataOptions**](MarketDataOptions.md) |  | [optional] [default to MarketDataOptions]
**version** | [**Version**](Version.md) |  | [optional] [default to Version]

```java
import com.finbourne.sdk.services.lusid.model.BondCurveData;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime baseDate = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime settlementDate = OffsetDateTime.now();
String domCcy = "example domCcy";
@javax.annotation.Nullable List<String> instrumentScopes = new List<String>();
List<BondCurveConstituent> constituents = new List<BondCurveConstituent>();
@javax.annotation.Nullable String lineage = "example lineage";
MarketDataOptions marketDataOptions = new MarketDataOptions();
Version version = new Version();


BondCurveData bondCurveDataInstance = new BondCurveData()
    .baseDate(baseDate)
    .settlementDate(settlementDate)
    .domCcy(domCcy)
    .instrumentScopes(instrumentScopes)
    .constituents(constituents)
    .lineage(lineage)
    .marketDataOptions(marketDataOptions)
    .version(version);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)