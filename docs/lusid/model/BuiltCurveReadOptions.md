# com.finbourne.sdk.services.lusid.model.BuiltCurveReadOptions
classname BuiltCurveReadOptions
Conventions for the zero rate and forward rate read off a rates curve. They do not change the curve.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**compounding** | **String** | The compounding of the zero rate. Optional and, if omitted, Continuous.                Supported string (enumeration) values are: [Continuous, Annual, SemiAnnual]. | [optional] [default to String]
**forwardPeriod** | **String** | The period of the forward rate, as a tenor, for example \&quot;6M\&quot;. Optional and, if omitted, 3M. | [optional] [default to String]
**dayCount** | **String** | The day count convention that turns dates into times for the zero rate and forward rate, for example  Act365F. Optional and, if omitted, the curve&#39;s own. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.BuiltCurveReadOptions;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String compounding = "example compounding";
@javax.annotation.Nullable String forwardPeriod = "example forwardPeriod";
@javax.annotation.Nullable String dayCount = "example dayCount";


BuiltCurveReadOptions builtCurveReadOptionsInstance = new BuiltCurveReadOptions()
    .compounding(compounding)
    .forwardPeriod(forwardPeriod)
    .dayCount(dayCount);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)