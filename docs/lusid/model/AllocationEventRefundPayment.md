# com.finbourne.sdk.services.lusid.model.AllocationEventRefundPayment
classname AllocationEventRefundPayment
One payment of a refund owed to an investor record on a booked capital call, as recorded.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**investorRecordId** | **String** | The investor record the refund is paid to. | [optional] [default to String]
**amount** | **java.math.BigDecimal** | The amount paid, in the event currency. Must be positive, no finer than the currency&#39;s minor unit, and no more than the refund still payable to the investor record on the event. | [optional] [default to java.math.BigDecimal]
**paidDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date the cash was paid out. Not before the receipt that created the refund payable, and not in a closed period (a Final or Candidate valuation point ending on or after it). | [optional] [default to OffsetDateTime]
**reference** | **String** | The caller&#39;s reference for the payment, for instance a payment instruction id. Posting the same reference again returns the event unchanged and writes nothing. | [optional] [default to String]
**postingId** | **String** | The identifier of the fund-side posting the payment was written under. | [optional] [default to String]
**stands** | **Boolean** | Whether the payment still stands. False once it has been reversed: the refund is then owed again. | [optional] [default to Boolean]
**commitmentLineId** | **String** | The commitment line whose refund the payment paid. | [optional] [default to String]
**reversedOn** | [**OffsetDateTime**](OffsetDateTime.md) | The date the payment&#39;s reversal was posted at, when it has been reversed. | [optional] [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.lusid.model.AllocationEventRefundPayment;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String investorRecordId = "example investorRecordId";
java.math.BigDecimal amount = new java.math.BigDecimal("100.00");
OffsetDateTime paidDate = OffsetDateTime.now();
@javax.annotation.Nullable String reference = "example reference";
@javax.annotation.Nullable String postingId = "example postingId";
Boolean stands = true;
@javax.annotation.Nullable String commitmentLineId = "example commitmentLineId";
@javax.annotation.Nullable OffsetDateTime reversedOn = OffsetDateTime.now();


AllocationEventRefundPayment allocationEventRefundPaymentInstance = new AllocationEventRefundPayment()
    .investorRecordId(investorRecordId)
    .amount(amount)
    .paidDate(paidDate)
    .reference(reference)
    .postingId(postingId)
    .stands(stands)
    .commitmentLineId(commitmentLineId)
    .reversedOn(reversedOn);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)