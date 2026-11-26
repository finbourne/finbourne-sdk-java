# com.finbourne.sdk.services.lusid.model.FixedBusinessDayLookbackActivityWindow
classname FixedBusinessDayLookbackActivityWindow
The activity window whose since bound on each side is a set number of business days before that side's  effectiveAt, counted in a time zone against optional holiday calendars, with each side configured on its own.  Stateless, so it is accepted under every effectiveAtProgression.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**left** | [**RecBusinessDayLookbackSide**](RecBusinessDayLookbackSide.md) |  | [default to RecBusinessDayLookbackSide]
**right** | [**RecBusinessDayLookbackSide**](RecBusinessDayLookbackSide.md) |  | [default to RecBusinessDayLookbackSide]
**windowType** | **String** | Polymorphic discriminator. Supported types: Contiguous, FixedPeriodLookback, FixedBusinessDayLookback. Contiguous requires effectiveAtProgression Series; the lookback types are accepted under any progression. Available values: Contiguous, FixedPeriodLookback, FixedBusinessDayLookback, Explicit, ClosedPeriod, ContiguousAsAt. | [default to String]

```java
import com.finbourne.sdk.services.lusid.model.FixedBusinessDayLookbackActivityWindow;
import java.util.*;
import java.lang.System;
import java.net.URI;

RecBusinessDayLookbackSide left = new RecBusinessDayLookbackSide();
RecBusinessDayLookbackSide right = new RecBusinessDayLookbackSide();
String windowType = "example windowType";


FixedBusinessDayLookbackActivityWindow fixedBusinessDayLookbackActivityWindowInstance = new FixedBusinessDayLookbackActivityWindow()
    .left(left)
    .right(right)
    .windowType(windowType);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)