# com.finbourne.sdk.services.lusid.model.CoreDateTolerance
classname CoreDateTolerance

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**referenceSide** | **String** | Reference side (source of truth). Available values: Left, Right. | [default to String]
**interval** | **String** | The allowed tolerance for date time core rule values. An ISO 8601 period of years, months, days, hours, minutes and seconds (P[n]Y[n]M[n]DT[n]H[n]M[n]S), e.g. P1D, P7D, PT12H or PT0.5S. Only the seconds can carry a fraction, to six places. Weeks are not supported: write P7D for P1W. Must be greater than zero, with no negative component. Evaluated in UTC, so P1D is exactly 24 hours. | [default to String]
**offset** | **String** | How the interval should be applied to the reference side value. Defaults to Either. Available values: Earlier, Later, Either. | [optional] [default to String]
**toleranceType** | **String** | Polymorphic discriminator. Supported types: CoreStringCross, CoreAttributeOptionality, CoreDateTolerance, Numeric, CoreMatchingSet. Available values: CoreStringCross, CoreAttributeOptionality, CoreDateTolerance, Numeric, CoreMatchingSet. | [default to String]
**ruleName** | **String** | The reference name of the rule that this tolerance relaxes. | [default to String]

```java
import com.finbourne.sdk.services.lusid.model.CoreDateTolerance;
import java.util.*;
import java.lang.System;
import java.net.URI;

String referenceSide = "example referenceSide";
String interval = "example interval";
@javax.annotation.Nullable String offset = "example offset";
String toleranceType = "example toleranceType";
String ruleName = "example ruleName";


CoreDateTolerance coreDateToleranceInstance = new CoreDateTolerance()
    .referenceSide(referenceSide)
    .interval(interval)
    .offset(offset)
    .toleranceType(toleranceType)
    .ruleName(ruleName);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)