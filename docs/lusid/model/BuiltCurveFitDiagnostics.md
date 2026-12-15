# com.finbourne.sdk.services.lusid.model.BuiltCurveFitDiagnostics
classname BuiltCurveFitDiagnostics
How well a curve fitted to bonds fits them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**method** | **String** | The form of the fitted curve: PenalisedSpline or NelsonSiegelSvensson. | [optional] [default to String]
**smoothingLevel** | **java.math.BigDecimal** | The smoothing level the curve was fitted at. Zero for NelsonSiegelSvensson, which has none. | [optional] [default to java.math.BigDecimal]
**rmsYieldError** | **java.math.BigDecimal** | The root-mean-square of the yield residuals of the bonds in the fit, as a decimal: 0.0001 is one basis point.  A bond flagged as an outlier is not counted; its own residual is reported with the bond. | [optional] [default to java.math.BigDecimal]
**maxYieldError** | **java.math.BigDecimal** | The largest yield residual of any bond in the fit, ignoring its sign, as a decimal.  A bond flagged as an outlier is not counted; its own residual is reported with the bond. | [optional] [default to java.math.BigDecimal]
**iterations** | **Integer** | The number of solver iterations the fit took. | [optional] [default to Integer]
**roughness** | **java.math.BigDecimal** | The roughness of the fitted forward rates: the integral of the square of their second derivative. | [optional] [default to java.math.BigDecimal]
**outlierCapReached** | **Boolean** | True when the curve was fitted with excludeOutliers and the flagging of outliers stopped at its cap of one  bond in five while another bond was still beyond the outlier threshold. That bond is in the fit. | [optional] [default to Boolean]
**convergenceSpeed** | **java.math.BigDecimal** | The Smith-Wilson convergence speed used, when the curve is extrapolated by Smith-Wilson. | [optional] [default to java.math.BigDecimal]
**bonds** | [**List&lt;BuiltCurveBondFit&gt;**](BuiltCurveBondFit.md) | The fit of each bond, in the order of the constituents of the curve. | [optional] [default to List<BuiltCurveBondFit>]

```java
import com.finbourne.sdk.services.lusid.model.BuiltCurveFitDiagnostics;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String method = "example method";
java.math.BigDecimal smoothingLevel = new java.math.BigDecimal("100.00");
java.math.BigDecimal rmsYieldError = new java.math.BigDecimal("100.00");
java.math.BigDecimal maxYieldError = new java.math.BigDecimal("100.00");
Integer iterations = new Integer("100.00");
java.math.BigDecimal roughness = new java.math.BigDecimal("100.00");
Boolean outlierCapReached = true;
@javax.annotation.Nullable java.math.BigDecimal convergenceSpeed = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable List<BuiltCurveBondFit> bonds = new List<BuiltCurveBondFit>();


BuiltCurveFitDiagnostics builtCurveFitDiagnosticsInstance = new BuiltCurveFitDiagnostics()
    .method(method)
    .smoothingLevel(smoothingLevel)
    .rmsYieldError(rmsYieldError)
    .maxYieldError(maxYieldError)
    .iterations(iterations)
    .roughness(roughness)
    .outlierCapReached(outlierCapReached)
    .convergenceSpeed(convergenceSpeed)
    .bonds(bonds);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)