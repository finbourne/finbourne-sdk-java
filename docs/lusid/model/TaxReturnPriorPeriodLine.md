# com.finbourne.sdk.services.lusid.model.TaxReturnPriorPeriodLine
classname TaxReturnPriorPeriodLine

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**periodId** | **String** | The label of the earlier period the line is for. | [optional] [default to String]
**lineA** | **java.math.BigDecimal** | Line A of the earlier period as its records now give it, less line A as filed, less any part an earlier return already carried. | [optional] [default to java.math.BigDecimal]
**lineD** | **java.math.BigDecimal** | The deemed-disposal instalments of the earlier period as its records now give them, less those filed, less any part an earlier return already carried. | [optional] [default to java.math.BigDecimal]
**lineLR** | **java.math.BigDecimal** | Line LR of the earlier period as its records now give it, less line LR as filed, less any part an earlier return already carried. | [optional] [default to java.math.BigDecimal]
**total** | **java.math.BigDecimal** | The sum of the line A, line D and line LR differences for the earlier period. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.TaxReturnPriorPeriodLine;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String periodId = "example periodId";
java.math.BigDecimal lineA = new java.math.BigDecimal("100.00");
java.math.BigDecimal lineD = new java.math.BigDecimal("100.00");
java.math.BigDecimal lineLR = new java.math.BigDecimal("100.00");
java.math.BigDecimal total = new java.math.BigDecimal("100.00");


TaxReturnPriorPeriodLine taxReturnPriorPeriodLineInstance = new TaxReturnPriorPeriodLine()
    .periodId(periodId)
    .lineA(lineA)
    .lineD(lineD)
    .lineLR(lineLR)
    .total(total);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)