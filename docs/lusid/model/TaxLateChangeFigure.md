# com.finbourne.sdk.services.lusid.model.TaxLateChangeFigure
classname TaxLateChangeFigure

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** | The name of the figure. Available values: LineA, LineD, LineLR, LedgerCapitalGainLoss. | [default to String]
**description** | **String** | A description of the figure. | [default to String]
**before** | **java.math.BigDecimal** | The figure as the return was finalised. | [default to java.math.BigDecimal]
**after** | **java.math.BigDecimal** | The figure as it stands at asAt. | [default to java.math.BigDecimal]
**change** | **java.math.BigDecimal** | The figure as it stands less the figure as finalised. | [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.TaxLateChangeFigure;
import java.util.*;
import java.lang.System;
import java.net.URI;

String name = "example name";
String description = "example description";
java.math.BigDecimal before = new java.math.BigDecimal("100.00");
java.math.BigDecimal after = new java.math.BigDecimal("100.00");
java.math.BigDecimal change = new java.math.BigDecimal("100.00");


TaxLateChangeFigure taxLateChangeFigureInstance = new TaxLateChangeFigure()
    .name(name)
    .description(description)
    .before(before)
    .after(after)
    .change(change);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)