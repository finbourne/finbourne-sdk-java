# com.finbourne.sdk.services.lusid.model.TaxLateChangeCorrections
classname TaxLateChangeCorrections

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from** | [**OffsetDateTime**](OffsetDateTime.md) | The start of the tax period, which the ledger was read from. | [default to OffsetDateTime]
**to** | [**OffsetDateTime**](OffsetDateTime.md) | The datetime the ledger was read to: the time of the request. | [default to OffsetDateTime]
**reversalTotal** | **java.math.BigDecimal** | The capital gain or loss the reversal lines take out of the ledger: the sum of the reversal lines in the realised and unrealised gain and loss buckets, with a gain positive. | [default to java.math.BigDecimal]
**trueUpTotal** | **java.math.BigDecimal** | The capital gain or loss the true-up lines put into the ledger, with a gain positive. | [default to java.math.BigDecimal]
**netTotal** | **java.math.BigDecimal** | The sum of reversalTotal and trueUpTotal. | [default to java.math.BigDecimal]
**lineCount** | **Integer** | The number of correction rows, however many are listed. | [default to Integer]
**lines** | [**List&lt;TaxLateChangeCorrectionLine&gt;**](TaxLateChangeCorrectionLine.md) | The correction lines summed to one row for each transaction, action and economic bucket, ordered by those. At most 500 are listed. | [default to List<TaxLateChangeCorrectionLine>]

```java
import com.finbourne.sdk.services.lusid.model.TaxLateChangeCorrections;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime from = OffsetDateTime.now();
OffsetDateTime to = OffsetDateTime.now();
java.math.BigDecimal reversalTotal = new java.math.BigDecimal("100.00");
java.math.BigDecimal trueUpTotal = new java.math.BigDecimal("100.00");
java.math.BigDecimal netTotal = new java.math.BigDecimal("100.00");
Integer lineCount = new Integer("100.00");
List<TaxLateChangeCorrectionLine> lines = new List<TaxLateChangeCorrectionLine>();


TaxLateChangeCorrections taxLateChangeCorrectionsInstance = new TaxLateChangeCorrections()
    .from(from)
    .to(to)
    .reversalTotal(reversalTotal)
    .trueUpTotal(trueUpTotal)
    .netTotal(netTotal)
    .lineCount(lineCount)
    .lines(lines);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)