# com.finbourne.sdk.services.lusid.model.WithholdingTaxClaimYearEnd
classname WithholdingTaxClaimYearEnd

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) | The effective datetime at which the year-end ends. | [default to OffsetDateTime]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt datetime at which the year-end read its transactions. A booking that was entered after it is not in the amounts of the year-end, unless the fund added it to the year-end as a post-close activity. | [default to OffsetDateTime]
**claimAmount** | **java.math.BigDecimal** | The amount of tax to reclaim that the year-end reported for the dividends of the claim, in the claim currency. The amounts of the year-end are found by the dividends of the claim, so they do not depend on the claim id. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. | [optional] [default to java.math.BigDecimal]
**status** | **String** | The status of the claim at the year-end, from the amounts that the year-end reported. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. Available values: Open, PartiallyReceived, FullyReceived, WrittenOff. | [optional] [default to String]
**received** | **java.math.BigDecimal** | The amount received in cash on the claim at the year-end, in the claim currency. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. | [optional] [default to java.math.BigDecimal]
**writtenOff** | **java.math.BigDecimal** | The amount written off on the claim at the year-end, in the claim currency. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. | [optional] [default to java.math.BigDecimal]
**outstanding** | **java.math.BigDecimal** | The amount that the claim still owed at the year-end, in the claim currency. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. | [optional] [default to java.math.BigDecimal]
**held** | **java.math.BigDecimal** | The cash that the claim held beyond its amount at the year-end, in the claim currency, with the sign of the claim amount. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. | [optional] [default to java.math.BigDecimal]
**windfall** | **java.math.BigDecimal** | The held cash of the claim that confirmations had taken as windfall at the year-end, in the claim currency, with the sign of the claim amount. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. | [optional] [default to java.math.BigDecimal]
**correctedSince** | **Boolean** | Whether the claim was corrected since the year-end: true when the claim at the year-end datetime, read at the asAt of the list, differs from what the year-end reported in claim amount, received, written off, held or windfall. A dividend that the year-end reported in the claim and that is in no claim now also counts. A booking that is dated after the year-end is in neither, so it is not a correction. | [default to Boolean]

```java
import com.finbourne.sdk.services.lusid.model.WithholdingTaxClaimYearEnd;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime effectiveAt = OffsetDateTime.now();
OffsetDateTime asAt = OffsetDateTime.now();
@javax.annotation.Nullable java.math.BigDecimal claimAmount = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable String status = "example status";
@javax.annotation.Nullable java.math.BigDecimal received = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal writtenOff = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal outstanding = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal held = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal windfall = new java.math.BigDecimal("100.00");
Boolean correctedSince = true;


WithholdingTaxClaimYearEnd withholdingTaxClaimYearEndInstance = new WithholdingTaxClaimYearEnd()
    .effectiveAt(effectiveAt)
    .asAt(asAt)
    .claimAmount(claimAmount)
    .status(status)
    .received(received)
    .writtenOff(writtenOff)
    .outstanding(outstanding)
    .held(held)
    .windfall(windfall)
    .correctedSince(correctedSince);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)