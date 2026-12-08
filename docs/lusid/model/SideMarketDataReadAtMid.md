# com.finbourne.sdk.services.lusid.model.SideMarketDataReadAtMid
classname SideMarketDataReadAtMid
A curve, volatility surface or yield or rate quote that the bid or offer side of a valuation point read at its mid  value, listed once for the side.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**side** | **String** | The side that read the mid value: Bid or Offer. | [default to String]
**marketData** | **String** | The curve, volatility surface or yield or rate quote the side read at its mid value. | [default to String]
**reason** | **String** | Why the side read it at mid. CurveOrSurfaceNotInStack: a curve or volatility surface that no rule in the side&#39;s market rules matches. YieldOrRateQuoteNotInStack: a yield or rate quote that no rule in the side&#39;s market rules matches. | [default to String]
**holdings** | **Integer** | How many of the fund&#39;s holdings depend on it on that side. | [default to Integer]

```java
import com.finbourne.sdk.services.lusid.model.SideMarketDataReadAtMid;
import java.util.*;
import java.lang.System;
import java.net.URI;

String side = "example side";
String marketData = "example marketData";
String reason = "example reason";
Integer holdings = new Integer("100.00");


SideMarketDataReadAtMid sideMarketDataReadAtMidInstance = new SideMarketDataReadAtMid()
    .side(side)
    .marketData(marketData)
    .reason(reason)
    .holdings(holdings);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)