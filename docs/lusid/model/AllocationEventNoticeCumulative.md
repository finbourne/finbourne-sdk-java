# com.finbourne.sdk.services.lusid.model.AllocationEventNoticeCumulative
classname AllocationEventNoticeCumulative
Cumulative balances to date for a partner on a notice.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**contributions** | **java.math.BigDecimal** | Cumulative contributions after the event. | [default to java.math.BigDecimal]
**distributions** | **java.math.BigDecimal** | Cumulative distributions after the event, tax withheld on the partner&#39;s behalf included, as the capital account&#39;s distributions row counts them. | [default to java.math.BigDecimal]
**recallable** | **java.math.BigDecimal** | Cumulative recallable distributions after the event. | [default to java.math.BigDecimal]
**taxWithheld** | **java.math.BigDecimal** | Tax withheld from the partner&#39;s distributions to date and paid to the tax authority on its behalf: counted in the cumulative distributions, so the cash the partner actually received is distributions less this. | [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.AllocationEventNoticeCumulative;
import java.util.*;
import java.lang.System;
import java.net.URI;

java.math.BigDecimal contributions = new java.math.BigDecimal("100.00");
java.math.BigDecimal distributions = new java.math.BigDecimal("100.00");
java.math.BigDecimal recallable = new java.math.BigDecimal("100.00");
java.math.BigDecimal taxWithheld = new java.math.BigDecimal("100.00");


AllocationEventNoticeCumulative allocationEventNoticeCumulativeInstance = new AllocationEventNoticeCumulative()
    .contributions(contributions)
    .distributions(distributions)
    .recallable(recallable)
    .taxWithheld(taxWithheld);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)