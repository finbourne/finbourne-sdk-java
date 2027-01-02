# com.finbourne.sdk.services.lusid.model.TaxTakeOnSignOffRequest
classname TaxTakeOnSignOffRequest
A request to sign off a chargeable gains take-on: the take-on date and the asAt of the reconciliation that was read.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) | The take-on date to sign off. | [default to OffsetDateTime]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt of the reconciliation that was read and is being signed off, as returned by GetTaxTakeOnReconciliation. | [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.lusid.model.TaxTakeOnSignOffRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime effectiveAt = OffsetDateTime.now();
OffsetDateTime asAt = OffsetDateTime.now();


TaxTakeOnSignOffRequest taxTakeOnSignOffRequestInstance = new TaxTakeOnSignOffRequest()
    .effectiveAt(effectiveAt)
    .asAt(asAt);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)