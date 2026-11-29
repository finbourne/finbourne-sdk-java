# com.finbourne.sdk.services.lusid.model.SwingSpreadApplied
classname SwingSpreadApplied
The stored spread applied to a share class's baseline price and the tier it came from.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bps** | **java.math.BigDecimal** | The spread applied, in basis points. | [default to java.math.BigDecimal]
**tierMatched** | [**SwingSpreadTierBounds**](SwingSpreadTierBounds.md) |  | [default to SwingSpreadTierBounds]
**measure** | **java.math.BigDecimal** | For a DilutionOfNav basis, the dilution of NAV the tier was matched on, as a percentage of the previous valuation point&#39;s NAV. Absent for the other bases, whose measure is the audit&#39;s netCashflow or netCashflowPctOfNav, and under an override that chose its tier. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.SwingSpreadApplied;
import java.util.*;
import java.lang.System;
import java.net.URI;

java.math.BigDecimal bps = new java.math.BigDecimal("100.00");
SwingSpreadTierBounds tierMatched = new SwingSpreadTierBounds();
@javax.annotation.Nullable java.math.BigDecimal measure = new java.math.BigDecimal("100.00");


SwingSpreadApplied swingSpreadAppliedInstance = new SwingSpreadApplied()
    .bps(bps)
    .tierMatched(tierMatched)
    .measure(measure);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)