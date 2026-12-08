# com.finbourne.sdk.services.lusid.model.SideHoldingNotPriced
classname SideHoldingNotPriced
A holding that the bid or offer side of a valuation point could not price, and why.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**side** | **String** | The side that could not be priced for the holding: Bid or Offer. | [default to String]
**instrument** | **String** | The holding&#39;s instrument, as its LUSID instrument id. | [default to String]
**units** | **java.math.BigDecimal** | The units held. | [default to java.math.BigDecimal]
**ruleStack** | **String** | The recipe&#39;s market rules the side&#39;s price was looked for in: bidMarketRules or offerMarketRules. | [default to String]
**reason** | **String** | Why the side could not be priced for the holding, naming the market data that was missing. | [default to String]

```java
import com.finbourne.sdk.services.lusid.model.SideHoldingNotPriced;
import java.util.*;
import java.lang.System;
import java.net.URI;

String side = "example side";
String instrument = "example instrument";
java.math.BigDecimal units = new java.math.BigDecimal("100.00");
String ruleStack = "example ruleStack";
String reason = "example reason";


SideHoldingNotPriced sideHoldingNotPricedInstance = new SideHoldingNotPriced()
    .side(side)
    .instrument(instrument)
    .units(units)
    .ruleStack(ruleStack)
    .reason(reason);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)