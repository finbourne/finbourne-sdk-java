# com.finbourne.sdk.services.lusid.model.ManagementFeeCurrencyTotals
classname ManagementFeeCurrencyTotals
The management fee totals over the partners charged in one currency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency** | **String** | The currency these totals are in. | [default to String]
**gross** | **java.math.BigDecimal** | The fee before offsets, rounded to the minor unit of the currency the fee is charged in. | [default to java.math.BigDecimal]
**offset** | **java.math.BigDecimal** | The offset applied to the fee. | [default to java.math.BigDecimal]
**net** | **java.math.BigDecimal** | The fee after offsets. | [default to java.math.BigDecimal]
**carriedForward** | **java.math.BigDecimal** | Offset in excess of the fee, carried forward to the next period. | [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.ManagementFeeCurrencyTotals;
import java.util.*;
import java.lang.System;
import java.net.URI;

String currency = "example currency";
java.math.BigDecimal gross = new java.math.BigDecimal("100.00");
java.math.BigDecimal offset = new java.math.BigDecimal("100.00");
java.math.BigDecimal net = new java.math.BigDecimal("100.00");
java.math.BigDecimal carriedForward = new java.math.BigDecimal("100.00");


ManagementFeeCurrencyTotals managementFeeCurrencyTotalsInstance = new ManagementFeeCurrencyTotals()
    .currency(currency)
    .gross(gross)
    .offset(offset)
    .net(net)
    .carriedForward(carriedForward);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)