# com.finbourne.sdk.services.lusid.model.ManagementFeeResplitRequest
classname ManagementFeeResplitRequest
The request to re-split a partnership fund's prepaid management fee periods between the fee payable and the  receivable from the manager.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**periodStart** | [**OffsetDateTime**](OffsetDateTime.md) | The start of the window to re-split, exclusive: every prepaid period whose window meets it is re-split. Defaults to the fund&#39;s earliest prepaid period. | [optional] [default to OffsetDateTime]
**periodEnd** | [**OffsetDateTime**](OffsetDateTime.md) | The end of the window to re-split, inclusive. Defaults to the latest prepaid period. | [optional] [default to OffsetDateTime]
**dryRun** | **Boolean** | When true, nothing is written and the response says which prepaid periods&#39; splits are out of date. Defaults to false. | [optional] [default to Boolean]

```java
import com.finbourne.sdk.services.lusid.model.ManagementFeeResplitRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable OffsetDateTime periodStart = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime periodEnd = OffsetDateTime.now();
Boolean dryRun = true;


ManagementFeeResplitRequest managementFeeResplitRequestInstance = new ManagementFeeResplitRequest()
    .periodStart(periodStart)
    .periodEnd(periodEnd)
    .dryRun(dryRun);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)