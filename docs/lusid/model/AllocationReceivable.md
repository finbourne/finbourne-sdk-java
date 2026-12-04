# com.finbourne.sdk.services.lusid.model.AllocationReceivable
classname AllocationReceivable
One investor's position on a booked capital call, on one register.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**investorRecordId** | **String** | The investor record. | [optional] [default to String]
**called** | **java.math.BigDecimal** | What the investor record was called for. | [optional] [default to java.math.BigDecimal]
**received** | **java.math.BigDecimal** | What has been received and applied so far. | [optional] [default to java.math.BigDecimal]
**outstanding** | **java.math.BigDecimal** | What is still owed. Never negative: an overpayment becomes a refund payable instead. | [optional] [default to java.math.BigDecimal]
**daysPastDue** | **Integer** | How many days past the due date the outstanding amount is, or zero when not yet due or nothing is owed. | [optional] [default to Integer]
**bucket** | **String** | The ageing bucket: Current, 1-30, 31-60, 61-90 or 90+. | [optional] [default to String]
**portfolio** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**side** | **String** | Whether the record owes on its own line (LP) or as a feeder&#39;s roll-up on the master (ROLLUP). | [optional] [default to String]
**refundPayable** | **java.math.BigDecimal** | What the fund still owes the investor record back: receipts beyond what it owed, less the refunds paid out. Zero once the event is reversed, when the reversal&#39;s own refund takes over. | [optional] [default to java.math.BigDecimal]
**defaulted** | **java.math.BigDecimal** | What a booked Default on the call moved to the defaulted state: still owed by the investor record, but no longer counted in outstanding as capital the fund expects. The general ledger does not move. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.AllocationReceivable;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String investorRecordId = "example investorRecordId";
java.math.BigDecimal called = new java.math.BigDecimal("100.00");
java.math.BigDecimal received = new java.math.BigDecimal("100.00");
java.math.BigDecimal outstanding = new java.math.BigDecimal("100.00");
Integer daysPastDue = new Integer("100.00");
@javax.annotation.Nullable String bucket = "example bucket";
ResourceId portfolio = new ResourceId();
@javax.annotation.Nullable String side = "example side";
java.math.BigDecimal refundPayable = new java.math.BigDecimal("100.00");
java.math.BigDecimal defaulted = new java.math.BigDecimal("100.00");


AllocationReceivable allocationReceivableInstance = new AllocationReceivable()
    .investorRecordId(investorRecordId)
    .called(called)
    .received(received)
    .outstanding(outstanding)
    .daysPastDue(daysPastDue)
    .bucket(bucket)
    .portfolio(portfolio)
    .side(side)
    .refundPayable(refundPayable)
    .defaulted(defaulted);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)