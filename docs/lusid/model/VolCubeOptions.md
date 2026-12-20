# com.finbourne.sdk.services.lusid.model.VolCubeOptions
classname VolCubeOptions
Options for configuring how an IrVolCubeData is interpreted.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**marketDataOptionsType** | **String** | Available values: CurveOptions, VolCubeOptions, BondCurveOptions. Available values: CurveOptions, VolCubeOptions, BondCurveOptions. | [default to String]
**dayCountConvention** | **String** | Day count convention the vols are quoted on. The cube places its expiry pillars on it, and a swaption priced off  the cube measures its time to expiry on it. Supported values: Actual360, Actual365, Act365F, Act365_25 and  ActualActual, or their aliases Act360, MoneyMarket, Act365, ActAct and ActActIsda. Default value: ActualActual. Available values: Actual360, Act360, MoneyMarket, Actual365, Act365, Thirty360, ThirtyU360, Bond, ThirtyE360, EuroBond, ActualActual, ActAct, ActActIsda, ActActIcma, ActActIsma, OneOne, Act364, Act365F, Act365L, Act365_25, Act252, Bus252, NL360, NL365, ActActAFB, Act365Cad, ThirtyActIsda, Thirty365Isda, ThirtyEActIsda, ThirtyE360Isda, ThirtyE365Isda, ThirtyU360EOM, Invalid. | [optional] [default to String]
**expiryInterpolation** | **String** | How a vol between two expiry pillars is read. LinearInVol (the default) interpolates the vol linearly in the  time to expiry. LinearInTotalVariance interpolates the total variance sigma^2 t linearly in it, t being the time  to expiry on DayCountConvention. Off the ends of the expiry axis the vol is held flat under either. The  underlying-tenor and strike axes are linear in vol under either. Supported values: LinearInVol,  LinearInTotalVariance. Default value: LinearInVol. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.VolCubeOptions;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String dayCountConvention = "example dayCountConvention";
@javax.annotation.Nullable String expiryInterpolation = "example expiryInterpolation";


VolCubeOptions volCubeOptionsInstance = new VolCubeOptions()
    .dayCountConvention(dayCountConvention)
    .expiryInterpolation(expiryInterpolation);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)