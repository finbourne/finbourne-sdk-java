# com.finbourne.sdk.services.lusid.model.AllocationEventNoticeTransfer
classname AllocationEventNoticeTransfer
The transfer a notice reports, from the leg the partner is on: the other party to the leg, the lines the  interest moves between, the fraction and the terms.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**counterpartyInvestorRecordId** | **String** | The investor record on the other side of the leg: the transferor on the transferee&#39;s notice, the transferee on the transferor&#39;s. Absent when the register does not say who holds the source line. | [optional] [default to String]
**fromLineId** | **String** | The register line the interest moves from. | [default to String]
**toLineId** | **String** | The register line the interest moves to. | [default to String]
**fraction** | **java.math.BigDecimal** | The fraction of the source line transferred. | [default to java.math.BigDecimal]
**pnlSplit** | **String** | How the period&#39;s profit and loss is split around the transfer date: InterimClose or DailyProration. | [default to String]
**consideration** | [**AllocationEventTransferConsideration**](AllocationEventTransferConsideration.md) |  | [optional] [default to AllocationEventTransferConsideration]
**consentReference** | **String** | A reference to the consent obtained for the transfer, when one was. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.AllocationEventNoticeTransfer;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String counterpartyInvestorRecordId = "example counterpartyInvestorRecordId";
String fromLineId = "example fromLineId";
String toLineId = "example toLineId";
java.math.BigDecimal fraction = new java.math.BigDecimal("100.00");
String pnlSplit = "example pnlSplit";
AllocationEventTransferConsideration consideration = new AllocationEventTransferConsideration();
@javax.annotation.Nullable String consentReference = "example consentReference";


AllocationEventNoticeTransfer allocationEventNoticeTransferInstance = new AllocationEventNoticeTransfer()
    .counterpartyInvestorRecordId(counterpartyInvestorRecordId)
    .fromLineId(fromLineId)
    .toLineId(toLineId)
    .fraction(fraction)
    .pnlSplit(pnlSplit)
    .consideration(consideration)
    .consentReference(consentReference);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)