# com.finbourne.sdk.services.lusid.model.PricingMethodologyOverrideTier
classname PricingMethodologyOverrideTier
The stored spread tier a fund manager chose to swing a valuation point's dealing price by.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tierIndex** | **Integer** | The tier&#39;s position, counted from zero, among the outflow tiers for a Bid decision or the inflow tiers for an Offer decision, on the pricing methodology in force at the valuation point. | [default to Integer]
**lowerBoundExclusive** | **java.math.BigDecimal** | The tier&#39;s lower bound when the decision was taken. | [default to java.math.BigDecimal]
**upperBoundInclusive** | **java.math.BigDecimal** | The tier&#39;s upper bound when the decision was taken. Absent for an unbounded tier. | [optional] [default to java.math.BigDecimal]
**bps** | **java.math.BigDecimal** | The tier&#39;s spread when the decision was taken, in basis points. | [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.PricingMethodologyOverrideTier;
import java.util.*;
import java.lang.System;
import java.net.URI;

Integer tierIndex = new Integer("100.00");
java.math.BigDecimal lowerBoundExclusive = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal upperBoundInclusive = new java.math.BigDecimal("100.00");
java.math.BigDecimal bps = new java.math.BigDecimal("100.00");


PricingMethodologyOverrideTier pricingMethodologyOverrideTierInstance = new PricingMethodologyOverrideTier()
    .tierIndex(tierIndex)
    .lowerBoundExclusive(lowerBoundExclusive)
    .upperBoundInclusive(upperBoundInclusive)
    .bps(bps);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)