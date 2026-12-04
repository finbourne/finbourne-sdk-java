# com.finbourne.sdk.services.lusid.model.AllocationEventReceipt
classname AllocationEventReceipt
One receipt of cash against a booked capital call, as recorded.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**investorRecordId** | **String** | The investor record the cash came from. | [optional] [default to String]
**amount** | **java.math.BigDecimal** | The cash received, in the event currency after any FX conversion. | [optional] [default to java.math.BigDecimal]
**receiptDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date the cash was received. | [optional] [default to OffsetDateTime]
**applied** | **java.math.BigDecimal** | How much of the receipt was applied to what the investor owed. | [optional] [default to java.math.BigDecimal]
**refund** | **java.math.BigDecimal** | How much of the receipt exceeded what the investor owed and became a refund payable. | [optional] [default to java.math.BigDecimal]
**paymentCurrency** | **String** | The ISO 4217 code of the currency the cash arrived in, when it differs from the event currency. | [optional] [default to String]
**paymentFxRate** | **java.math.BigDecimal** | The rate the payment was converted at, as units of event currency per unit of payment currency. Required with a payment currency. | [optional] [default to java.math.BigDecimal]
**fxDifference** | **java.math.BigDecimal** | The part of the difference between the payment converted at the notice rate and at the payment rate that the fund did not absorb; positive when the rate moved against the fund. Zero without a notice rate. | [optional] [default to java.math.BigDecimal]
**bankCharge** | **java.math.BigDecimal** | Any bank charge deducted from the cash before it arrived, in the event currency. | [optional] [default to java.math.BigDecimal]
**bankChargeBearer** | **String** | Who bears the bank charge: Partner leaves it outstanding on the investor, Fund books it as a fund expense. Defaults to the map&#39;s policy. | [optional] [default to String]
**shortfallWrittenOff** | **java.math.BigDecimal** | Any small shortfall within the map&#39;s tolerance that was written off rather than left outstanding. | [optional] [default to java.math.BigDecimal]
**postingId** | **String** | The identifier of the receipt posting on the investor&#39;s line. | [optional] [default to String]
**settledLineId** | **String** | The register line the receipt settled, as the booking posted it. Written by the booking, not by the caller; absent on a receipt recorded before the line was kept. | [optional] [default to String]
**reference** | **String** | The caller&#39;s reference the receipt was recorded under, as sent. Absent on a receipt sent without one. | [optional] [default to String]
**stands** | **Boolean** | Whether the receipt still stands. False once it has been reversed, which only a cure is: it then settles nothing. | [optional] [default to Boolean]
**isCure** | **Boolean** | Whether the receipt cured a defaulted receivable: part of it settled what a Default moved to the defaulted state. | [optional] [default to Boolean]
**cured** | **java.math.BigDecimal** | How much of what the receipt applied cured a defaulted receivable; 0 for any other receipt. | [optional] [default to java.math.BigDecimal]
**reversedOn** | [**OffsetDateTime**](OffsetDateTime.md) | The date the receipt&#39;s reversal was posted at, when it has been reversed. | [optional] [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.lusid.model.AllocationEventReceipt;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String investorRecordId = "example investorRecordId";
java.math.BigDecimal amount = new java.math.BigDecimal("100.00");
OffsetDateTime receiptDate = OffsetDateTime.now();
java.math.BigDecimal applied = new java.math.BigDecimal("100.00");
java.math.BigDecimal refund = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable String paymentCurrency = "example paymentCurrency";
@javax.annotation.Nullable java.math.BigDecimal paymentFxRate = new java.math.BigDecimal("100.00");
java.math.BigDecimal fxDifference = new java.math.BigDecimal("100.00");
java.math.BigDecimal bankCharge = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable String bankChargeBearer = "example bankChargeBearer";
java.math.BigDecimal shortfallWrittenOff = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable String postingId = "example postingId";
@javax.annotation.Nullable String settledLineId = "example settledLineId";
@javax.annotation.Nullable String reference = "example reference";
Boolean stands = true;
Boolean isCure = true;
java.math.BigDecimal cured = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable OffsetDateTime reversedOn = OffsetDateTime.now();


AllocationEventReceipt allocationEventReceiptInstance = new AllocationEventReceipt()
    .investorRecordId(investorRecordId)
    .amount(amount)
    .receiptDate(receiptDate)
    .applied(applied)
    .refund(refund)
    .paymentCurrency(paymentCurrency)
    .paymentFxRate(paymentFxRate)
    .fxDifference(fxDifference)
    .bankCharge(bankCharge)
    .bankChargeBearer(bankChargeBearer)
    .shortfallWrittenOff(shortfallWrittenOff)
    .postingId(postingId)
    .settledLineId(settledLineId)
    .reference(reference)
    .stands(stands)
    .isCure(isCure)
    .cured(cured)
    .reversedOn(reversedOn);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)