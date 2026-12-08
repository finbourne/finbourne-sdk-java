# com.finbourne.sdk.services.lusid.model.PricingMethodologyOverride
classname PricingMethodologyOverride
The fund manager's override a share class's dealing price follows instead of the pricing methodology's proposal,  and who made it when.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**decision** | **String** | The basis the dealing price is published on: Mid, Bid, Offer or Baseline. Baseline deals at the swing policy&#39;s baseline, unswung. Mid deals at the mid unit price the NAV type strikes: on a Mid baseline that is the baseline, and on a Bid or Offer baseline it moves the price to the mid, which is refused when the NAV type strikes on a quote side. Bid or Offer is refused when it is the side the baseline is already at. Under a Stored spread source the spread for Bid or Offer is the stored tier the override chooses or, for an approval, the tier the engine&#39;s proposal to that side matched, whatever the net cashflow is afterwards. Under a Market spread source Bid or Offer reads that side&#39;s price as the swing policy&#39;s marketSwingIncludeNdc sets, including notional dealing costs unless it is false, which every active NAV type&#39;s valuation recipe must publish. The override cannot choose. | [default to String]
**reason** | **String** | Why the fund manager overrode the methodology&#39;s decision. Null when the fund manager approved the engine&#39;s proposal without giving a reason. | [optional] [default to String]
**user** | **String** | The user who made the override. | [optional] [default to String]
**timestamp** | [**OffsetDateTime**](OffsetDateTime.md) | When the override was made. | [default to OffsetDateTime]
**netCashflow** | **java.math.BigDecimal** | The fund&#39;s net dealing cashflow the decision was taken on, in the fund currency, read as at the override&#39;s timestamp. An inflow is positive and an outflow negative. A net that moves within its swing tier leaves the decision standing, so this can differ from the audit&#39;s current netCashflow, and both are kept on the final valuation point. Null when the swing policy approves automatically, or the decision was taken before the net was recorded. | [optional] [default to java.math.BigDecimal]
**tier** | [**PricingMethodologyOverrideTier**](PricingMethodologyOverrideTier.md) |  | [optional] [default to PricingMethodologyOverrideTier]

```java
import com.finbourne.sdk.services.lusid.model.PricingMethodologyOverride;
import java.util.*;
import java.lang.System;
import java.net.URI;

String decision = "example decision";
@javax.annotation.Nullable String reason = "example reason";
@javax.annotation.Nullable String user = "example user";
OffsetDateTime timestamp = OffsetDateTime.now();
@javax.annotation.Nullable java.math.BigDecimal netCashflow = new java.math.BigDecimal("100.00");
PricingMethodologyOverrideTier tier = new PricingMethodologyOverrideTier();


PricingMethodologyOverride pricingMethodologyOverrideInstance = new PricingMethodologyOverride()
    .decision(decision)
    .reason(reason)
    .user(user)
    .timestamp(timestamp)
    .netCashflow(netCashflow)
    .tier(tier);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)