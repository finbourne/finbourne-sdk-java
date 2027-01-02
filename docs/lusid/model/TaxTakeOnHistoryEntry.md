# com.finbourne.sdk.services.lusid.model.TaxTakeOnHistoryEntry
classname TaxTakeOnHistoryEntry
One entry in the history of a chargeable gains take-on: a sign-off, a reopening, or a sign-off withdrawn as it was made.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | **String** | SignOff, Reopen, Void for a sign-off that was withdrawn as it was made because the take-on records changed underneath it, or LockWithoutSignOff. A LockWithoutSignOff entry is always the last one and is not a recorded step: it reports that portfolios are locked while no sign-off is in force, as a sign-off or a reopening that failed part way leaves them. Sign the take-on off again to complete it, or reopen it to release them. | [optional] [default to String]
**by** | **String** | The identifier of the user who took the action. Absent on a LockWithoutSignOff entry. | [optional] [default to String]
**at** | [**OffsetDateTime**](OffsetDateTime.md) | The datetime the action was taken. On a LockWithoutSignOff entry, the asAt the status was read at. | [optional] [default to OffsetDateTime]
**takeOnDate** | [**OffsetDateTime**](OffsetDateTime.md) | The take-on date the action applied to. On a LockWithoutSignOff entry, the date the portfolios are locked up to. | [optional] [default to OffsetDateTime]
**reconciliationAsAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt of the reconciliation that was signed off. Absent on a reopening. | [optional] [default to OffsetDateTime]
**reason** | **String** | The reason given for a reopening. On a LockWithoutSignOff entry, the portfolios that are locked and what to do. Absent on a sign-off. | [optional] [default to String]
**summary** | [**TaxTakeOnCheckSummary**](TaxTakeOnCheckSummary.md) |  | [optional] [default to TaxTakeOnCheckSummary]

```java
import com.finbourne.sdk.services.lusid.model.TaxTakeOnHistoryEntry;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String action = "example action";
@javax.annotation.Nullable String by = "example by";
OffsetDateTime at = OffsetDateTime.now();
OffsetDateTime takeOnDate = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime reconciliationAsAt = OffsetDateTime.now();
@javax.annotation.Nullable String reason = "example reason";
TaxTakeOnCheckSummary summary = new TaxTakeOnCheckSummary();


TaxTakeOnHistoryEntry taxTakeOnHistoryEntryInstance = new TaxTakeOnHistoryEntry()
    .action(action)
    .by(by)
    .at(at)
    .takeOnDate(takeOnDate)
    .reconciliationAsAt(reconciliationAsAt)
    .reason(reason)
    .summary(summary);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)