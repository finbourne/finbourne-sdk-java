# com.finbourne.sdk.services.lusid.model.TaxTakeOnSignOffDetails
classname TaxTakeOnSignOffDetails
The sign-off of a chargeable gains take-on: who signed it off, when, and the reconciliation they signed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**signedOffBy** | **String** | The identifier of the user who signed the take-on off. | [optional] [default to String]
**signedOffAt** | [**OffsetDateTime**](OffsetDateTime.md) | The datetime the take-on was signed off. | [optional] [default to OffsetDateTime]
**takeOnDate** | [**OffsetDateTime**](OffsetDateTime.md) | The take-on date that was signed off. While the sign-off is in force, no set holdings, adjust holdings or cancellation of either dated on or before it is accepted on a locked portfolio. | [optional] [default to OffsetDateTime]
**reconciliationAsAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt of the reconciliation that was signed off. | [optional] [default to OffsetDateTime]
**summary** | [**TaxTakeOnCheckSummary**](TaxTakeOnCheckSummary.md) |  | [optional] [default to TaxTakeOnCheckSummary]
**lockedFunds** | [**List&lt;ResourceId&gt;**](ResourceId.md) | The scope and code of each fund whose portfolios the sign-off locks: the fund itself and, for a company, each member fund within its return. Every portfolio of each fund is locked, the fund&#39;s own portfolios as well as those its tax figures are read from. | [optional] [default to List<ResourceId>]

```java
import com.finbourne.sdk.services.lusid.model.TaxTakeOnSignOffDetails;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String signedOffBy = "example signedOffBy";
OffsetDateTime signedOffAt = OffsetDateTime.now();
OffsetDateTime takeOnDate = OffsetDateTime.now();
OffsetDateTime reconciliationAsAt = OffsetDateTime.now();
TaxTakeOnCheckSummary summary = new TaxTakeOnCheckSummary();
@javax.annotation.Nullable List<ResourceId> lockedFunds = new List<ResourceId>();


TaxTakeOnSignOffDetails taxTakeOnSignOffDetailsInstance = new TaxTakeOnSignOffDetails()
    .signedOffBy(signedOffBy)
    .signedOffAt(signedOffAt)
    .takeOnDate(takeOnDate)
    .reconciliationAsAt(reconciliationAsAt)
    .summary(summary)
    .lockedFunds(lockedFunds);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)