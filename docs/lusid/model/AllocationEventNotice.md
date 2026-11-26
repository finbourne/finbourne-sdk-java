# com.finbourne.sdk.services.lusid.model.AllocationEventNotice
classname AllocationEventNotice
A capital call or distribution notice for one partner on an allocation event: the lines allocated to the  partner, the net amount due, the partner's unfunded commitment rolled through the event, cumulative balances  for the partner and the general partner, and a DRAFT watermark while the event is not yet booked.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fund** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**event** | [**AllocationEventNoticeEvent**](AllocationEventNoticeEvent.md) |  | [default to AllocationEventNoticeEvent]
**partner** | [**AllocationEventNoticePartner**](AllocationEventNoticePartner.md) |  | [default to AllocationEventNoticePartner]
**currency** | **String** | The currency the notice amounts are expressed in. | [default to String]
**lines** | [**List&lt;AllocationEventNoticeLine&gt;**](AllocationEventNoticeLine.md) | The notice lines, one per component of the partner&#39;s allocation. Tax withheld from a distribution on the partner&#39;s behalf is its own line, under the Distribution: Withholding Tax transaction type, as part of what is distributed. | [default to List<AllocationEventNoticeLine>]
**netAmountDue** | **java.math.BigDecimal** | The net amount due, positive when the partner pays the fund and negative when the fund pays the partner. On a distribution it is what the partner is paid: the lines less any tax withheld on the partner&#39;s behalf. | [default to java.math.BigDecimal]
**taxWithheld** | **java.math.BigDecimal** | Tax withheld from the distribution on the partner&#39;s behalf: distributed to the partner but paid to the tax authority rather than to them, so it is not in the net amount due. Zero when nothing was withheld. | [default to java.math.BigDecimal]
**unfundedReconciliation** | [**AllocationEventNoticeUnfundedReconciliation**](AllocationEventNoticeUnfundedReconciliation.md) |  | [default to AllocationEventNoticeUnfundedReconciliation]
**cumulative** | [**AllocationEventNoticeCumulative**](AllocationEventNoticeCumulative.md) |  | [default to AllocationEventNoticeCumulative]
**gpColumn** | [**AllocationEventNoticeCumulative**](AllocationEventNoticeCumulative.md) |  | [optional] [default to AllocationEventNoticeCumulative]
**wire** | [**AllocationEventNoticeWire**](AllocationEventNoticeWire.md) |  | [optional] [default to AllocationEventNoticeWire]
**paymentHold** | [**AllocationPaymentHold**](AllocationPaymentHold.md) |  | [optional] [default to AllocationPaymentHold]
**transfer** | [**AllocationEventNoticeTransfer**](AllocationEventNoticeTransfer.md) |  | [optional] [default to AllocationEventNoticeTransfer]
**watermark** | **String** | DRAFT until the allocation event is booked, otherwise null. | [optional] [default to String]
**callCreditApplied** | **java.math.BigDecimal** | The call credit an earlier equalisation kept for the partner that this call draws on, as a positive amount. The lines show the partner&#39;s gross share; the net amount due is that share less the credit applied. Zero when no credit was applied. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.AllocationEventNotice;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId fund = new ResourceId();
AllocationEventNoticeEvent event = new AllocationEventNoticeEvent();
AllocationEventNoticePartner partner = new AllocationEventNoticePartner();
String currency = "example currency";
List<AllocationEventNoticeLine> lines = new List<AllocationEventNoticeLine>();
java.math.BigDecimal netAmountDue = new java.math.BigDecimal("100.00");
java.math.BigDecimal taxWithheld = new java.math.BigDecimal("100.00");
AllocationEventNoticeUnfundedReconciliation unfundedReconciliation = new AllocationEventNoticeUnfundedReconciliation();
AllocationEventNoticeCumulative cumulative = new AllocationEventNoticeCumulative();
AllocationEventNoticeCumulative gpColumn = new AllocationEventNoticeCumulative();
AllocationEventNoticeWire wire = new AllocationEventNoticeWire();
AllocationPaymentHold paymentHold = new AllocationPaymentHold();
AllocationEventNoticeTransfer transfer = new AllocationEventNoticeTransfer();
@javax.annotation.Nullable String watermark = "example watermark";
java.math.BigDecimal callCreditApplied = new java.math.BigDecimal("100.00");


AllocationEventNotice allocationEventNoticeInstance = new AllocationEventNotice()
    .fund(fund)
    .event(event)
    .partner(partner)
    .currency(currency)
    .lines(lines)
    .netAmountDue(netAmountDue)
    .taxWithheld(taxWithheld)
    .unfundedReconciliation(unfundedReconciliation)
    .cumulative(cumulative)
    .gpColumn(gpColumn)
    .wire(wire)
    .paymentHold(paymentHold)
    .transfer(transfer)
    .watermark(watermark)
    .callCreditApplied(callCreditApplied);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)