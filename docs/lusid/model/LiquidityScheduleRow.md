# com.finbourne.sdk.services.lusid.model.LiquidityScheduleRow
classname LiquidityScheduleRow
How fast the holdings a row matches can be sold or redeemed under a scenario. Rows are read in order and only  the first row that matches a holding applies to it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **String** | The code of the row, unique within the schedule. Reported as the rule on each holding the row matches. | [default to String]
**instrumentFilter** | **String** | A filter in the language of a price shift&#39;s filter, read against each valuation row; scope and identifiers[...] are not supported. The row may also be read directly with AddressKeys[...], for example AddressKeys[CustodianAccount/CustodianAccountId/Code]. When omitted the row matches every holding. | [optional] [default to String]
**frequency** | **String** | How often the holding can be sold or redeemed, as a positive tenor such as &#39;1M&#39; or &#39;1BD&#39;, where BD counts weekdays. | [optional] [default to String]
**notice** | **String** | The notice needed before a window, as a positive tenor. Omit for no notice. | [optional] [default to String]
**settlement** | **String** | The time from a window to cash, as a positive tenor. Omit for cash on the window date. | [optional] [default to String]
**fractionPerWindow** | **java.math.BigDecimal** | The share of the holding&#39;s value that can leave in one window, above 0 and up to 1. | [optional] [default to java.math.BigDecimal]
**suspendedFor** | **String** | No window opens before the effective date plus this positive tenor. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.LiquidityScheduleRow;
import java.util.*;
import java.lang.System;
import java.net.URI;

String code = "example code";
@javax.annotation.Nullable String instrumentFilter = "example instrumentFilter";
@javax.annotation.Nullable String frequency = "example frequency";
@javax.annotation.Nullable String notice = "example notice";
@javax.annotation.Nullable String settlement = "example settlement";
@javax.annotation.Nullable java.math.BigDecimal fractionPerWindow = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable String suspendedFor = "example suspendedFor";


LiquidityScheduleRow liquidityScheduleRowInstance = new LiquidityScheduleRow()
    .code(code)
    .instrumentFilter(instrumentFilter)
    .frequency(frequency)
    .notice(notice)
    .settlement(settlement)
    .fractionPerWindow(fractionPerWindow)
    .suspendedFor(suspendedFor);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)