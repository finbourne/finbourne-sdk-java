# com.finbourne.sdk.services.lusid.model.TaxTakeOnStatusResponse
classname TaxTakeOnStatusResponse
How far the chargeable gains take-on of a Fund or company has got, with the sign-off in force and the history of sign-offs and reopenings.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fundId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**state** | **String** | How far the take-on has got: NotStarted when no take-on record is loaded on or before the take-on date, Loaded when records are loaded and a check fails, Reconciled when no check fails and at least one passes, SignedOff when it has been signed off and not reopened. Available values: NotStarted, Loaded, Reconciled, SignedOff. | [optional] [default to String]
**takeOnDate** | [**OffsetDateTime**](OffsetDateTime.md) | The take-on date the status is for: the date that was signed off when the take-on is signed off, otherwise the effectiveAt of the request. | [optional] [default to OffsetDateTime]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt the status was read at. | [optional] [default to OffsetDateTime]
**isCompany** | **Boolean** | True when the Fund is a company, so the checks cover each of its member funds within the return. | [optional] [default to Boolean]
**summary** | [**TaxTakeOnCheckSummary**](TaxTakeOnCheckSummary.md) |  | [optional] [default to TaxTakeOnCheckSummary]
**signOff** | [**TaxTakeOnSignOffDetails**](TaxTakeOnSignOffDetails.md) |  | [optional] [default to TaxTakeOnSignOffDetails]
**history** | [**List&lt;TaxTakeOnHistoryEntry&gt;**](TaxTakeOnHistoryEntry.md) | Every sign-off and reopening of the take-on, oldest first, followed by a LockWithoutSignOff entry when portfolios are locked while no sign-off is in force. | [optional] [default to List<TaxTakeOnHistoryEntry>]

```java
import com.finbourne.sdk.services.lusid.model.TaxTakeOnStatusResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId fundId = new ResourceId();
@javax.annotation.Nullable String state = "example state";
OffsetDateTime takeOnDate = OffsetDateTime.now();
OffsetDateTime asAt = OffsetDateTime.now();
Boolean isCompany = true;
TaxTakeOnCheckSummary summary = new TaxTakeOnCheckSummary();
TaxTakeOnSignOffDetails signOff = new TaxTakeOnSignOffDetails();
@javax.annotation.Nullable List<TaxTakeOnHistoryEntry> history = new List<TaxTakeOnHistoryEntry>();


TaxTakeOnStatusResponse taxTakeOnStatusResponseInstance = new TaxTakeOnStatusResponse()
    .fundId(fundId)
    .state(state)
    .takeOnDate(takeOnDate)
    .asAt(asAt)
    .isCompany(isCompany)
    .summary(summary)
    .signOff(signOff)
    .history(history);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)