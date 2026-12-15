# com.finbourne.sdk.services.lusid.model.BuildComplexMarketDataRequest
classname BuildComplexMarketDataRequest
Names a curve to build and read. The curve is named in one of two ways, and exactly one must be given:  by its stored identity (`marketDataId`), or by a recipe and a market data key (`recipeId` and `marketDataKey`).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effectiveAt** | **String** | The effective datetime or cut label on which to build the curve. | [default to String]
**marketDataId** | [**ComplexMarketDataId**](ComplexMarketDataId.md) |  | [optional] [default to ComplexMarketDataId]
**recipeId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**marketDataKey** | **String** | The market data key a pricer would ask for, in full and without wildcards, for example \&quot;Rates.USD.USDOIS\&quot;.  Requires &#x60;recipeId&#x60;. | [optional] [default to String]
**marketDataOverrides** | [**MarketDataOverrides**](MarketDataOverrides.md) |  | [optional] [default to MarketDataOverrides]
**dates** | [**List&lt;OffsetDateTime&gt;**](OffsetDateTime.md) | Further dates at which to read the curve, beyond its own nodes, which are always returned.  Dates and tenors together may number at most 200. | [optional] [default to List<OffsetDateTime>]
**tenors** | **List&lt;String&gt;** | Further points at which to read the curve, as tenors from the curve&#39;s base date, for example \&quot;5Y\&quot;.  For more information on tenors, see [Specifying tenors in LUSID](https://support.lusid.com/docs/specifying-tenors-in-lusid)  Dates and tenors together may number at most 200. | [optional] [default to List<String>]
**options** | [**BuiltCurveReadOptions**](BuiltCurveReadOptions.md) |  | [optional] [default to BuiltCurveReadOptions]

```java
import com.finbourne.sdk.services.lusid.model.BuildComplexMarketDataRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String effectiveAt = "example effectiveAt";
ComplexMarketDataId marketDataId = new ComplexMarketDataId();
ResourceId recipeId = new ResourceId();
@javax.annotation.Nullable String marketDataKey = "example marketDataKey";
MarketDataOverrides marketDataOverrides = new MarketDataOverrides();
@javax.annotation.Nullable List<OffsetDateTime> dates = new List<OffsetDateTime>();
@javax.annotation.Nullable List<String> tenors = new List<String>();
BuiltCurveReadOptions options = new BuiltCurveReadOptions();


BuildComplexMarketDataRequest buildComplexMarketDataRequestInstance = new BuildComplexMarketDataRequest()
    .effectiveAt(effectiveAt)
    .marketDataId(marketDataId)
    .recipeId(recipeId)
    .marketDataKey(marketDataKey)
    .marketDataOverrides(marketDataOverrides)
    .dates(dates)
    .tenors(tenors)
    .options(options);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)