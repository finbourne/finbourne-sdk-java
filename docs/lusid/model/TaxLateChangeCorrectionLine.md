# com.finbourne.sdk.services.lusid.model.TaxLateChangeCorrectionLine
classname TaxLateChangeCorrectionLine

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transactionId** | **String** | The identifier of the transaction, or other source, the lines were posted for. | [default to String]
**journalEntryAction** | **String** | Whether the lines reverse what the ledger held or post it again. Available values: Reversal, TrueUp. | [default to String]
**accountingDate** | [**OffsetDateTime**](OffsetDateTime.md) | The earliest date the lines are accounted for on. | [default to OffsetDateTime]
**activityDate** | [**OffsetDateTime**](OffsetDateTime.md) | The earliest date of the activity the lines correct. | [default to OffsetDateTime]
**instrumentId** | **String** | The LUSID unique identifier of the lines&#39; instrument: the security&#39;s, where the lines are on a security and on the cash it settles in. | [optional] [default to String]
**economicBucket** | **String** | The economic bucket of the lines. | [default to String]
**baseAmount** | **java.math.BigDecimal** | The sum of the lines in the base currency of the Fund, signed as the ledger signs them: a debit is positive. | [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.TaxLateChangeCorrectionLine;
import java.util.*;
import java.lang.System;
import java.net.URI;

String transactionId = "example transactionId";
String journalEntryAction = "example journalEntryAction";
OffsetDateTime accountingDate = OffsetDateTime.now();
OffsetDateTime activityDate = OffsetDateTime.now();
@javax.annotation.Nullable String instrumentId = "example instrumentId";
String economicBucket = "example economicBucket";
java.math.BigDecimal baseAmount = new java.math.BigDecimal("100.00");


TaxLateChangeCorrectionLine taxLateChangeCorrectionLineInstance = new TaxLateChangeCorrectionLine()
    .transactionId(transactionId)
    .journalEntryAction(journalEntryAction)
    .accountingDate(accountingDate)
    .activityDate(activityDate)
    .instrumentId(instrumentId)
    .economicBucket(economicBucket)
    .baseAmount(baseAmount);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)