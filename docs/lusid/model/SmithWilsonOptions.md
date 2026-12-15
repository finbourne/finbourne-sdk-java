# com.finbourne.sdk.services.lusid.model.SmithWilsonOptions
classname SmithWilsonOptions
The parameters of a Smith-Wilson extrapolation. The curve itself is used up to the last liquid point.  Past it, the forward rate converges to the ultimate forward rate.  In a rates risk run the curve past the last liquid point is extrapolated again from the bumped curve up to  that point. So a bump at a risk point after the last liquid point moves the rate there by less than the bump.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ultimateForwardRate** | **java.math.BigDecimal** | The long-run rate the curve converges to, annually compounded, as a decimal: 0.033 is 3.3%.  On a rates curve it is the long-run nominal forward rate. On an inflation curve it is the long-run  inflation rate. It is never a real rate. | [default to java.math.BigDecimal]
**lastLiquidPoint** | **String** | The maturity up to which the curve itself is used, as a tenor of at least one year, for example 20Y.  It must not be after the last cash flow of the bonds the curve is fitted to.  For more information on tenors, see [Specifying tenors in LUSID](https://support.lusid.com/docs/specifying-tenors-in-lusid) | [default to String]
**convergenceSpeed** | **java.math.BigDecimal** | The convergence speed. Give this or &#x60;convergencePoint&#x60;, not both. | [optional] [default to java.math.BigDecimal]
**convergencePoint** | **String** | The maturity by which the forward rate is within one basis point of the ultimate forward rate, as a tenor  after the last liquid point, for example 60Y. The convergence speed used is then the smallest, not below 0.05,  that achieves it. Give this or &#x60;convergenceSpeed&#x60;, not both. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.SmithWilsonOptions;
import java.util.*;
import java.lang.System;
import java.net.URI;

java.math.BigDecimal ultimateForwardRate = new java.math.BigDecimal("100.00");
String lastLiquidPoint = "example lastLiquidPoint";
@javax.annotation.Nullable java.math.BigDecimal convergenceSpeed = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable String convergencePoint = "example convergencePoint";


SmithWilsonOptions smithWilsonOptionsInstance = new SmithWilsonOptions()
    .ultimateForwardRate(ultimateForwardRate)
    .lastLiquidPoint(lastLiquidPoint)
    .convergenceSpeed(convergenceSpeed)
    .convergencePoint(convergencePoint);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)