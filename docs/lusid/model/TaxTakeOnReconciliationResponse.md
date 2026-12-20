# com.finbourne.sdk.services.lusid.model.TaxTakeOnReconciliationResponse
classname TaxTakeOnReconciliationResponse
The reconciliation of a chargeable gains take-on: what LUSID holds against the take-on as loaded, one row for each check.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fundId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**effectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) | The take-on date the reconciliation was read at. | [optional] [default to OffsetDateTime]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt the reconciliation was read at. | [optional] [default to OffsetDateTime]
**isCompany** | **Boolean** | True when the Fund is a company, so the checks cover each of its member funds within the return. | [optional] [default to Boolean]
**summary** | [**TaxTakeOnCheckSummary**](TaxTakeOnCheckSummary.md) |  | [optional] [default to TaxTakeOnCheckSummary]
**checks** | [**List&lt;TaxTakeOnCheckRow&gt;**](TaxTakeOnCheckRow.md) | The checks, one row for each item compared. | [optional] [default to List<TaxTakeOnCheckRow>]

```java
import com.finbourne.sdk.services.lusid.model.TaxTakeOnReconciliationResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId fundId = new ResourceId();
OffsetDateTime effectiveAt = OffsetDateTime.now();
OffsetDateTime asAt = OffsetDateTime.now();
Boolean isCompany = true;
TaxTakeOnCheckSummary summary = new TaxTakeOnCheckSummary();
@javax.annotation.Nullable List<TaxTakeOnCheckRow> checks = new List<TaxTakeOnCheckRow>();


TaxTakeOnReconciliationResponse taxTakeOnReconciliationResponseInstance = new TaxTakeOnReconciliationResponse()
    .fundId(fundId)
    .effectiveAt(effectiveAt)
    .asAt(asAt)
    .isCompany(isCompany)
    .summary(summary)
    .checks(checks);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)