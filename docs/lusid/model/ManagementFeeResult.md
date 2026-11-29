# com.finbourne.sdk.services.lusid.model.ManagementFeeResult
classname ManagementFeeResult
The outcome of a management fee calculation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fundId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**periodStart** | [**OffsetDateTime**](OffsetDateTime.md) | The start of the fee period, exclusive. | [default to OffsetDateTime]
**periodEnd** | [**OffsetDateTime**](OffsetDateTime.md) | The end of the fee period, inclusive. | [default to OffsetDateTime]
**basis** | **String** | The capital base the fee is charged on. Available values: Auto, CommittedCapital, InvestedCapital. Auto charges on committed capital until the investment period ends and on invested capital after. | [default to String]
**lines** | [**List&lt;ManagementFeeLine&gt;**](ManagementFeeLine.md) | The fee per partner. | [default to List<ManagementFeeLine>]
**totals** | [**ManagementFeeTotals**](ManagementFeeTotals.md) |  | [optional] [default to ManagementFeeTotals]
**bookedTransactionIds** | **List&lt;String&gt;** | The identifiers of the transactions booked, if any. | [default to List<String>]
**fundTransactionIds** | **List&lt;String&gt;** | The identifiers of the fee transactions the run holds in the fund&#39;s own books, one per partner and fee component, when the run was booked. | [optional] [default to List<String>]
**warnings** | **List&lt;String&gt;** | What booking the run noticed but did not refuse, each starting with its code, for example a payment to the manager on the fee payable in a currency other than the fee&#39;s, which settles none of the payable an offset is set against (FeePaymentCurrencyIgnored), or a prepaid period in the year to the run&#39;s period end whose split between the fee payable and the receivable from the manager is out of date, because a payment to the manager was booked, amended or cancelled since it was derived (FeePrepaidSplitStale): its balances are provisional until the period is re-split. Absent when there is nothing to warn of. | [optional] [default to List<String>]
**totalsByCurrency** | [**List&lt;ManagementFeeCurrencyTotals&gt;**](ManagementFeeCurrencyTotals.md) | The totals per currency the partners are charged the fee in, on every run, whether they are charged in one currency or several. | [optional] [default to List<ManagementFeeCurrencyTotals>]

```java
import com.finbourne.sdk.services.lusid.model.ManagementFeeResult;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId fundId = new ResourceId();
OffsetDateTime periodStart = OffsetDateTime.now();
OffsetDateTime periodEnd = OffsetDateTime.now();
String basis = "example basis";
List<ManagementFeeLine> lines = new List<ManagementFeeLine>();
ManagementFeeTotals totals = new ManagementFeeTotals();
List<String> bookedTransactionIds = new List<String>();
@javax.annotation.Nullable List<String> fundTransactionIds = new List<String>();
@javax.annotation.Nullable List<String> warnings = new List<String>();
@javax.annotation.Nullable List<ManagementFeeCurrencyTotals> totalsByCurrency = new List<ManagementFeeCurrencyTotals>();


ManagementFeeResult managementFeeResultInstance = new ManagementFeeResult()
    .fundId(fundId)
    .periodStart(periodStart)
    .periodEnd(periodEnd)
    .basis(basis)
    .lines(lines)
    .totals(totals)
    .bookedTransactionIds(bookedTransactionIds)
    .fundTransactionIds(fundTransactionIds)
    .warnings(warnings)
    .totalsByCurrency(totalsByCurrency);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)