# com.finbourne.sdk.services.lusid.model.WashSaleTakeOn
classname WashSaleTakeOn
What a tax-lot taken on by a portfolio elected into the UsWashSales loss deferral regime already carries under  the US wash sale rule: the disallowed losses sitting in its shares and the date their holding period runs from

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**adjustment** | **java.math.BigDecimal** |  | [default to java.math.BigDecimal]
**holdingStartDate** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.lusid.model.WashSaleTakeOn;
import java.util.*;
import java.lang.System;
import java.net.URI;

java.math.BigDecimal adjustment = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable OffsetDateTime holdingStartDate = OffsetDateTime.now();


WashSaleTakeOn washSaleTakeOnInstance = new WashSaleTakeOn()
    .adjustment(adjustment)
    .holdingStartDate(holdingStartDate);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)