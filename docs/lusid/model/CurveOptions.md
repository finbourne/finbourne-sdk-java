# com.finbourne.sdk.services.lusid.model.CurveOptions
classname CurveOptions
Options for configuring how ComplexMarketData representing a 'curve' is interpreted.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**marketDataOptionsType** | **String** | Available values: CurveOptions, VolCubeOptions, BondCurveOptions. Available values: CurveOptions, VolCubeOptions, BondCurveOptions. | [default to String]
**dayCountConvention** | **String** | Day count convention of the curve. Default value: Act360. Available values: Actual360, Act360, MoneyMarket, Actual365, Act365, Thirty360, ThirtyU360, Bond, ThirtyE360, EuroBond, ActualActual, ActAct, ActActIsda, ActActIcma, ActActIsma, OneOne, Act364, Act365F, Act365L, Act365_25, Act252, Bus252, NL360, NL365, ActActAFB, Act365Cad, ThirtyActIsda, Thirty365Isda, ThirtyEActIsda, ThirtyE360Isda, ThirtyE365Isda, ThirtyU360EOM, Invalid. | [optional] [default to String]
**frontExtrapolationType** | **String** | What type of extrapolation is used to build the curve  Imagine that the curve is facing the observer(you), then the \&quot;front\&quot; direction is the closest point on the curve onward.    example: 0D tenor to past  Default value: Flat. Available values: None, Flat, Linear, SmithWilson. | [optional] [default to String]
**backExtrapolationType** | **String** | What type of extrapolation is used to build the curve.    Imagine that the curve is facing the observer(you), then the \&quot;back\&quot; direction is the furthest point on the curve onward.  example: 30Y tenor to infinity    Default value: Flat. Available values: None, Flat, Linear, SmithWilson. | [optional] [default to String]
**interpolationType** | **String** | What type of interpolation is used to build the curve. Default value: LinearOnRates. Available values: LinearOnRates, LinearOnLogOfRates, LinearOnDiscountFactors, LinearOnLogDiscountFactors, PiecewiseLinearForward, MonotoneConvex, LinearOnLogProbability. | [optional] [default to String]
**originAnchor** | **String** | How the curve builder anchors the origin of a bootstrapped curve, i.e. the value the curve  carries in front of its shortest calibration instrument. Default value: ZeroRate, the  historical anchor, under which existing curves are unchanged. Available values: ZeroRate, FirstInstrumentRate. | [optional] [default to String]
**smithWilson** | [**SmithWilsonOptions**](SmithWilsonOptions.md) |  | [optional] [default to SmithWilsonOptions]

```java
import com.finbourne.sdk.services.lusid.model.CurveOptions;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String dayCountConvention = "example dayCountConvention";
@javax.annotation.Nullable String frontExtrapolationType = "example frontExtrapolationType";
@javax.annotation.Nullable String backExtrapolationType = "example backExtrapolationType";
@javax.annotation.Nullable String interpolationType = "example interpolationType";
@javax.annotation.Nullable String originAnchor = "example originAnchor";
SmithWilsonOptions smithWilson = new SmithWilsonOptions();


CurveOptions curveOptionsInstance = new CurveOptions()
    .dayCountConvention(dayCountConvention)
    .frontExtrapolationType(frontExtrapolationType)
    .backExtrapolationType(backExtrapolationType)
    .interpolationType(interpolationType)
    .originAnchor(originAnchor)
    .smithWilson(smithWilson);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)