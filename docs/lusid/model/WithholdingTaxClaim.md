# com.finbourne.sdk.services.lusid.model.WithholdingTaxClaim
classname WithholdingTaxClaim

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**claimId** | **String** | The id of the claim: the id of the instrument event that booked its dividends, or the id of the dividend transaction when the dividend is not from an event. The claims of one event that differ in custodian account, currency, pay date or direction have the same id. | [default to String]
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**fundId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**lusidInstrumentId** | **String** | The LUSID instrument id of the instrument that paid the dividend. | [default to String]
**custodianAccountId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**currency** | **String** | The currency of the claim. | [default to String]
**claimAmount** | **java.math.BigDecimal** | The amount of tax to reclaim, in the claim currency: the total of the parts. | [default to java.math.BigDecimal]
**baseCurrency** | **String** | The base currency of the portfolio. | [default to String]
**baseAmountAtCreation** | **java.math.BigDecimal** | The claim amount in the base currency, at the exchange rate of each dividend&#39;s trade date. Null when a dividend recorded no rate. | [optional] [default to java.math.BigDecimal]
**baseOutstandingAtCreation** | **java.math.BigDecimal** | The amount still owed in the base currency, at the exchange rate of each dividend&#39;s trade date. Null when a dividend recorded no rate. | [optional] [default to java.math.BigDecimal]
**tradeDate** | [**OffsetDateTime**](OffsetDateTime.md) | The trade date of the dividends that created the claim. The earliest one, if they differ. | [default to OffsetDateTime]
**payDate** | [**OffsetDateTime**](OffsetDateTime.md) | The datetime at which the claim falls due: the contractual settlement date of its reclaim legs. | [default to OffsetDateTime]
**status** | **String** | The status of the claim, from the totals of its parts. Available values: Open, PartiallyReceived, FullyReceived, WrittenOff. | [default to String]
**received** | **java.math.BigDecimal** | The amount received in cash, in the claim currency: the total of the parts. | [default to java.math.BigDecimal]
**writtenOff** | **java.math.BigDecimal** | The amount written off, in the claim currency: the total of the parts. | [default to java.math.BigDecimal]
**outstanding** | **java.math.BigDecimal** | The amount still owed, in the claim currency: the total of the parts. | [default to java.math.BigDecimal]
**ageInDays** | **Integer** | The age of the claim in whole days, from its pay date to the effective datetime of the query. It is negative before the pay date. | [default to Integer]
**instructionIds** | **List&lt;String&gt;** | The ids of the settlement instructions that settled or wrote off a part of the claim, once each, in settlement date order. | [default to List<String>]
**held** | **java.math.BigDecimal** | The cash that the parts of the claim hold beyond their amounts, in the claim currency, with the sign of the claim amount: the total of the parts. Zero when they hold none. | [optional] [default to java.math.BigDecimal]
**windfall** | **java.math.BigDecimal** | The held cash that confirmations took as windfall, in the claim currency, with the sign of the claim amount: the total of the parts. Zero when none is confirmed. | [optional] [default to java.math.BigDecimal]
**taxMarket** | **String** | The tax market of the claim: the country of the instrument that paid the dividend, as the withholding tax calculation read it. Null when it read none, or when it read different ones for the dividends of the claim. | [optional] [default to String]
**deadline** | [**OffsetDateTime**](OffsetDateTime.md) | The last day on which the claim is in time, at midnight UTC: the claim is in time for the whole of that UTC day. It comes from the claim deadline dataset of the withholding tax configuration of the portfolio, or of its fund when the portfolio has no withholding tax parameters of its own. Null when that configuration names no claim deadline dataset, or when no deadline applies to the claim. | [optional] [default to OffsetDateTime]
**noDeadlineReason** | **String** | Why a claim that still owes money has no deadline although its portfolio has a claim deadline dataset: NoDeadlineRow when no claim deadline was in force on the pay date for the tax market of the claim, NoTaxMarket when the claim has no tax market, or TaxMarketsDiffer when its dividends read different tax markets. The parts of a claim owe money together. Null for any other claim. Available values: NoDeadlineRow, NoTaxMarket, TaxMarketsDiffer. | [optional] [default to String]
**flags** | **List&lt;String&gt;** | The reasons to look at the claim at the effective datetime of the list, in a fixed order: Expired when the claim still owes money after its deadline, DeMinimis when the claim still owes money and its baseOutstandingAtCreation is at or below the de minimis cut-off that applies to it, NoDeadline when the claim still owes money and no claim deadline applies to it, CashHeld when a part of the claim holds cash beyond its amount, also when another part still owes money, Overreceived when a correction caused held cash, and CorrectedUp when a correction raised the claim after a write-off or a receipt. A flag is for the whole claim, also when only one part raises it. Empty when the claim has none. Available values: Expired, DeMinimis, NoDeadline, CashHeld, Overreceived, CorrectedUp. | [optional] [default to List<String>]
**parts** | [**List&lt;WithholdingTaxClaimPart&gt;**](WithholdingTaxClaimPart.md) | The parts of the claim: one for each dividend of the claim and each sub-holding key that the dividend booked a reclaim leg under. A claim has at least one part. | [default to List<WithholdingTaxClaimPart>]
**futureBookings** | [**List&lt;WithholdingTaxClaimFutureBooking&gt;**](WithholdingTaxClaimFutureBooking.md) | The receipts, write-offs and confirmations of held cash that are booked on the claim for a datetime after the effective datetime of the list, in date order. The list shows what is booked: the amounts and the status of the claim do not count them, and a booking is not shared over the parts. A booking that names an event shows on each claim of the event that it can settle, with its whole amount, so one booking can show on more than one claim. Empty when the claim has none. | [default to List<WithholdingTaxClaimFutureBooking>]
**instructions** | [**List&lt;WithholdingTaxClaimInstruction&gt;**](WithholdingTaxClaimInstruction.md) | The receipts, write-offs and confirmations of held cash that LUSID applied to the claim, and those that name the claim and that LUSID applied to no claim, dated up to the effective datetime of the list, in date order. Each one shows what LUSID did with it. Empty when the claim has none. | [default to List<WithholdingTaxClaimInstruction>]
**correctedUpBy** | **java.math.BigDecimal** | The amount by which a correction raised the claim after a write-off or a receipt that covers all its parts, in the claim currency: the claim amount now, less the claim amount that LUSID recorded on that booking. The booking with the latest settlement date decides, so a later booking that records the corrected claim clears it. It shows while the claim owes money and owes no more than that rise. For a claim of one part it is the amount of the part. It has no value when no such booking shows a rise. | [optional] [default to java.math.BigDecimal]
**overreceivedBy** | **java.math.BigDecimal** | The part of the held cash of the claim that a correction caused, in the claim currency, with the sign of the claim amount: the amount by which the claim is now below the claim amount that LUSID recorded on a receipt that covers all its parts, up to the held cash. For a claim of one part it is the amount of the part. It has no value when no correction caused held cash. | [optional] [default to java.math.BigDecimal]
**yearEnd** | [**WithholdingTaxClaimYearEnd**](WithholdingTaxClaimYearEnd.md) |  | [optional] [default to WithholdingTaxClaimYearEnd]
**deMinimisNotCheckedReason** | **String** | Why the list did not check whether a claim that still owes money is de minimis, although the withholding tax configuration of its portfolio names a de minimis cut-off dataset: NoAccess when the caller may not read that dataset or every row of it, TableNotUsable when the dataset cannot be used as a cut-off table, NoBaseAmount when the claim has no baseOutstandingAtCreation, or KeysDiffer when its dividends read different tax markets or instrument types. A claim that was not checked has no DeMinimis flag, and that does not mean it is not de minimis. Null for any other claim. Available values: NoAccess, TableNotUsable, NoBaseAmount, KeysDiffer. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.WithholdingTaxClaim;
import java.util.*;
import java.lang.System;
import java.net.URI;

String claimId = "example claimId";
ResourceId portfolioId = new ResourceId();
ResourceId fundId = new ResourceId();
String lusidInstrumentId = "example lusidInstrumentId";
ResourceId custodianAccountId = new ResourceId();
String currency = "example currency";
java.math.BigDecimal claimAmount = new java.math.BigDecimal("100.00");
String baseCurrency = "example baseCurrency";
@javax.annotation.Nullable java.math.BigDecimal baseAmountAtCreation = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal baseOutstandingAtCreation = new java.math.BigDecimal("100.00");
OffsetDateTime tradeDate = OffsetDateTime.now();
OffsetDateTime payDate = OffsetDateTime.now();
String status = "example status";
java.math.BigDecimal received = new java.math.BigDecimal("100.00");
java.math.BigDecimal writtenOff = new java.math.BigDecimal("100.00");
java.math.BigDecimal outstanding = new java.math.BigDecimal("100.00");
Integer ageInDays = new Integer("100.00");
List<String> instructionIds = new List<String>();
java.math.BigDecimal held = new java.math.BigDecimal("100.00");
java.math.BigDecimal windfall = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable String taxMarket = "example taxMarket";
@javax.annotation.Nullable OffsetDateTime deadline = OffsetDateTime.now();
@javax.annotation.Nullable String noDeadlineReason = "example noDeadlineReason";
@javax.annotation.Nullable List<String> flags = new List<String>();
List<WithholdingTaxClaimPart> parts = new List<WithholdingTaxClaimPart>();
List<WithholdingTaxClaimFutureBooking> futureBookings = new List<WithholdingTaxClaimFutureBooking>();
List<WithholdingTaxClaimInstruction> instructions = new List<WithholdingTaxClaimInstruction>();
@javax.annotation.Nullable java.math.BigDecimal correctedUpBy = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal overreceivedBy = new java.math.BigDecimal("100.00");
WithholdingTaxClaimYearEnd yearEnd = new WithholdingTaxClaimYearEnd();
@javax.annotation.Nullable String deMinimisNotCheckedReason = "example deMinimisNotCheckedReason";


WithholdingTaxClaim withholdingTaxClaimInstance = new WithholdingTaxClaim()
    .claimId(claimId)
    .portfolioId(portfolioId)
    .fundId(fundId)
    .lusidInstrumentId(lusidInstrumentId)
    .custodianAccountId(custodianAccountId)
    .currency(currency)
    .claimAmount(claimAmount)
    .baseCurrency(baseCurrency)
    .baseAmountAtCreation(baseAmountAtCreation)
    .baseOutstandingAtCreation(baseOutstandingAtCreation)
    .tradeDate(tradeDate)
    .payDate(payDate)
    .status(status)
    .received(received)
    .writtenOff(writtenOff)
    .outstanding(outstanding)
    .ageInDays(ageInDays)
    .instructionIds(instructionIds)
    .held(held)
    .windfall(windfall)
    .taxMarket(taxMarket)
    .deadline(deadline)
    .noDeadlineReason(noDeadlineReason)
    .flags(flags)
    .parts(parts)
    .futureBookings(futureBookings)
    .instructions(instructions)
    .correctedUpBy(correctedUpBy)
    .overreceivedBy(overreceivedBy)
    .yearEnd(yearEnd)
    .deMinimisNotCheckedReason(deMinimisNotCheckedReason);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)