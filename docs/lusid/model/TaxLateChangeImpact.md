# com.finbourne.sdk.services.lusid.model.TaxLateChangeImpact
classname TaxLateChangeImpact

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**taxPeriod** | [**TaxAccountingPeriod**](TaxAccountingPeriod.md) |  | [default to TaxAccountingPeriod]
**returnStatus** | **String** | The status of the period&#39;s tax return at asAt. A return has late changes only once it is Final. Available values: Draft, Prepared, Reviewed, SignedOff, Final. | [default to String]
**finalAsAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt the return went Final, which the tax records are compared from. Absent when the return is not Final, in which case nothing is compared. | [optional] [default to OffsetDateTime]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt the tax records as they stand were read at. | [default to OffsetDateTime]
**hasLateChanges** | **Boolean** | Whether any item of the tax records changed, or any transaction or instrument event that can reach them was written, since the return went Final. | [default to Boolean]
**impactDigest** | **String** | Identifies the late changes found: two reads that find the same changed items and the same late transactions give the same digest, whatever asAt each was made at. Absent when the return is not Final. | [optional] [default to String]
**acknowledged** | **Boolean** | Whether the late changes this digest identifies have been acknowledged: true when the latest acknowledgement recorded by asAt is of this digest. It goes back to false when the period&#39;s records change again. | [default to Boolean]
**figures** | [**List&lt;TaxLateChangeFigure&gt;**](TaxLateChangeFigure.md) | The headline figures of the return as it was finalised and as it stands. Empty when the return is not Final. | [default to List<TaxLateChangeFigure>]
**changedItemCounts** | [**List&lt;TaxLateChangeItemCount&gt;**](TaxLateChangeItemCount.md) | The number of changed items at each level of the tax records. Empty when the return is not Final. | [default to List<TaxLateChangeItemCount>]
**provisionsCompared** | **Boolean** | Whether the provisions are among the items compared. False where the provisions of more than 12 valuation points would have to be computed again, in which case the other levels are still compared. | [default to Boolean]
**lateTransactions** | [**List&lt;TaxLateTransaction&gt;**](TaxLateTransaction.md) | The transactions of the Fund&#39;s own portfolios, dated on or before the end of the tax period, that were added, amended or cancelled since the return went Final, ordered by portfolio and transaction id. At most 500 are listed. | [default to List<TaxLateTransaction>]
**lateTransactionCount** | **Integer** | The number of late transactions, however many are listed. | [default to Integer]
**instrumentEvents** | [**List&lt;TaxChangeCause&gt;**](TaxChangeCause.md) | The instrument events on instruments the Fund holds or has traded that were created, amended or cancelled since the return went Final. | [default to List<TaxChangeCause>]
**corrections** | [**TaxLateChangeCorrections**](TaxLateChangeCorrections.md) |  | [default to TaxLateChangeCorrections]
**acknowledgements** | [**List&lt;TaxLateChangeAcknowledgement&gt;**](TaxLateChangeAcknowledgement.md) | The acknowledgements recorded against the return&#39;s late changes by asAt, oldest first. Each is of the late changes as they stood when it was made, which its impactDigest identifies. | [default to List<TaxLateChangeAcknowledgement>]

```java
import com.finbourne.sdk.services.lusid.model.TaxLateChangeImpact;
import java.util.*;
import java.lang.System;
import java.net.URI;

TaxAccountingPeriod taxPeriod = new TaxAccountingPeriod();
String returnStatus = "example returnStatus";
@javax.annotation.Nullable OffsetDateTime finalAsAt = OffsetDateTime.now();
OffsetDateTime asAt = OffsetDateTime.now();
Boolean hasLateChanges = true;
@javax.annotation.Nullable String impactDigest = "example impactDigest";
Boolean acknowledged = true;
List<TaxLateChangeFigure> figures = new List<TaxLateChangeFigure>();
List<TaxLateChangeItemCount> changedItemCounts = new List<TaxLateChangeItemCount>();
Boolean provisionsCompared = true;
List<TaxLateTransaction> lateTransactions = new List<TaxLateTransaction>();
Integer lateTransactionCount = new Integer("100.00");
List<TaxChangeCause> instrumentEvents = new List<TaxChangeCause>();
TaxLateChangeCorrections corrections = new TaxLateChangeCorrections();
List<TaxLateChangeAcknowledgement> acknowledgements = new List<TaxLateChangeAcknowledgement>();


TaxLateChangeImpact taxLateChangeImpactInstance = new TaxLateChangeImpact()
    .taxPeriod(taxPeriod)
    .returnStatus(returnStatus)
    .finalAsAt(finalAsAt)
    .asAt(asAt)
    .hasLateChanges(hasLateChanges)
    .impactDigest(impactDigest)
    .acknowledged(acknowledged)
    .figures(figures)
    .changedItemCounts(changedItemCounts)
    .provisionsCompared(provisionsCompared)
    .lateTransactions(lateTransactions)
    .lateTransactionCount(lateTransactionCount)
    .instrumentEvents(instrumentEvents)
    .corrections(corrections)
    .acknowledgements(acknowledgements);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)