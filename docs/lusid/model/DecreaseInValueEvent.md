# com.finbourne.sdk.services.lusid.model.DecreaseInValueEvent
classname DecreaseInValueEvent
Decrease in Value Event (DECR) — a reduction in the face value of a single share or the value of fund assets, with  the number of shares in circulation unchanged. The data on the event chooses its shape: with cash elections the  holder is repaid cash, as on a capital distribution; with a new instrument the holding moves to the new ISIN like  for like, as on a change; with neither only the par value changes and nothing is booked. One event carries one  shape: load a notification with a cash and a new-identifier option as two events.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instrumentEventType** | **String** | The Type of Event. Available values: TransitionEvent, InformationalEvent, OpenEvent, CloseEvent, StockSplitEvent, BondDefaultEvent, CashDividendEvent, AmortisationEvent, CashFlowEvent, ExerciseEvent, ResetEvent, TriggerEvent, RawVendorEvent, InformationalErrorEvent, BondCouponEvent, DividendReinvestmentEvent, AccumulationEvent, BondPrincipalEvent, DividendOptionEvent, MaturityEvent, FxForwardSettlementEvent, ExpiryEvent, ScripDividendEvent, StockDividendEvent, ReverseStockSplitEvent, CapitalDistributionEvent, SpinOffEvent, MergerEvent, FutureExpiryEvent, SwapCashFlowEvent, SwapPrincipalEvent, CreditPremiumCashFlowEvent, CdsCreditEvent, CdxCreditEvent, MbsCouponEvent, MbsPrincipalEvent, BonusIssueEvent, MbsPrincipalWriteOffEvent, MbsInterestDeferralEvent, MbsInterestShortfallEvent, TenderEvent, CallOnIntermediateSecuritiesEvent, IntermediateSecuritiesDistributionEvent, OptionExercisePhysicalEvent, OptionExerciseCashEvent, ProtectionPayoutCashFlowEvent, TermDepositInterestEvent, TermDepositPrincipalEvent, EarlyRedemptionEvent, FutureMarkToMarketEvent, AdjustGlobalCommitmentEvent, ContractInitialisationEvent, DrawdownEvent, LoanInterestRepaymentEvent, UpdateDepositAmountEvent, LoanPrincipalRepaymentEvent, DepositInterestPaymentEvent, DepositCloseEvent, LoanFacilityContractRolloverEvent, RepurchaseOfferEvent, RepoPartialClosureEvent, RepoCashFlowEvent, FlexibleRepoInterestPaymentEvent, FlexibleRepoCashFlowEvent, FlexibleRepoCollateralEvent, ConversionEvent, FlexibleRepoPartialClosureEvent, FlexibleRepoFullClosureEvent, CapletFloorletCashFlowEvent, EarlyCloseOutEvent, DepositRollEvent, ConsentEvent, DrawingEvent, CapitalGainsDistributionEvent, ExchangeOfferEvent, DutchAuctionEvent, WorthlessEvent, PutRedemptionEvent, LoanFacilityDelayedCompensationPaymentEvent, InterestPaymentEvent, PriorityIssueEvent, ClassActionEvent, BankruptcyEvent, LiquidationPaymentEvent, PartialDefeasanceEvent, SecurityWriteOffEvent, WarrantsExerciseEvent, PariPassuEvent, ChangeEvent, PikBondCouponEvent, PikBondCashCouponEvent, PikBondInterestCapitalisationEvent, PikBondPrincipalEvent, DelistingEvent, PikBondInterestEvent, CommodityForwardCashSettlementEvent, PaymentInKindEvent, CommodityForwardPhysicalSettlementEvent, CancelSwapEvent, BondOptionTerminationEvent, TerminationEvent, CommodityCalendarSwapCashFlowEvent, DepositSweepEvent, BondForwardCashSettlementEvent, BondForwardTerminationEvent, AmendCommitmentEvent, CapitalCallEvent, FundDistributionEvent, NavReportEvent, DividendSuspensionEvent, LoanInterestCapitalisationEvent, TotalReturnSwapCashFlowEvent, GlobalLoanFacilityReinitialisationEvent, InvestorLoanFacilityReinitialisationEvent, CapitalCallReceiptEvent, RecallableCapitalExpiryEvent, CapitalInterestTransferEvent, FacilityDrawEvent, FacilityRepaymentEvent, FacilityInterestEvent, FacilityCommitmentFeeEvent, InstalmentCallEvent, DepositInterestCapitalisationEvent, PartialRedemptionWithoutReductionOfNominalValueEvent, StripBondCashflowEvent, CapitalisationEvent, SharesPremiumDividendEvent, CashDistributionFromNonEligibleSecuritiesSalesEvent, InflationIndexationEvent, InterestPaymentWithPrincipalEvent, IncreaseInValueEvent, FlexibleRepoCollateralSubstitutionEvent, DecreaseInValueEvent, OddLotSalePurchaseEvent, FullCallEvent, PartialCallEvent, CashOnAccountEvent, InformationNoticeEvent, MbsMaturityEvent. | [default to String]
**announcementDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date the decrease in value was announced. | [optional] [default to OffsetDateTime]
**exDate** | [**OffsetDateTime**](OffsetDateTime.md) | The ex date: the entitlement date and trade date of a cash repayment. Required with cash elections; must be  null in every other shape. | [optional] [default to OffsetDateTime]
**recordDate** | [**OffsetDateTime**](OffsetDateTime.md) | The record date: the entitlement date and trade date where the holding moves to a new instrument. Required  with a new instrument, optional with cash elections, and must be null when only the par value changes. | [optional] [default to OffsetDateTime]
**paymentDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date the holder is paid the cash or receives the new instrument. Required with cash elections or a new  instrument; must be null when only the par value changes. | [optional] [default to OffsetDateTime]
**effectiveDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date the new par value applies. Required when only the par value changes; optional otherwise. | [optional] [default to OffsetDateTime]
**cashElections** | [**List&lt;CashElection&gt;**](CashElection.md) | The cash elections of a repayment, one per offered currency, each keyed with a unique identifier. One  election when Mandatory; two or more when MandatoryWithChoices. Null or empty when no cash is paid. | [optional] [default to List<CashElection>]
**newInstrument** | [**NewInstrument**](NewInstrument.md) |  | [optional] [default to NewInstrument]
**carryRelationships** | **String** | Whether, and in which direction, the old instrument&#39;s relationships are carried onto the new instrument:  None, Outward or Both. When not supplied, the outward relationships are carried. Must be null without a new  instrument. Available values: None, Outward, Both. | [optional] [default to String]
**parValuePropertyKey** | **String** | The key of the instrument property that holds the par value, for example Instrument/Ops/ParValue. It is  left out of the copy of the old instrument&#39;s properties, so the new instrument keeps its own value.  Required with a new instrument; must be null otherwise. | [optional] [default to String]
**previousParValue** | **java.math.BigDecimal** | The par value per share before the event. Recorded only: it books nothing and writes no property. | [optional] [default to java.math.BigDecimal]
**newParValue** | **java.math.BigDecimal** | The par value per share after the event. Recorded only: it books nothing and writes no property. | [optional] [default to java.math.BigDecimal]
**parValueCurrency** | **String** | The currency of both par values. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.DecreaseInValueEvent;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable OffsetDateTime announcementDate = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime exDate = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime recordDate = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime paymentDate = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime effectiveDate = OffsetDateTime.now();
@javax.annotation.Nullable List<CashElection> cashElections = new List<CashElection>();
NewInstrument newInstrument = new NewInstrument();
@javax.annotation.Nullable String carryRelationships = "example carryRelationships";
@javax.annotation.Nullable String parValuePropertyKey = "example parValuePropertyKey";
@javax.annotation.Nullable java.math.BigDecimal previousParValue = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal newParValue = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable String parValueCurrency = "example parValueCurrency";


DecreaseInValueEvent decreaseInValueEventInstance = new DecreaseInValueEvent()
    .announcementDate(announcementDate)
    .exDate(exDate)
    .recordDate(recordDate)
    .paymentDate(paymentDate)
    .effectiveDate(effectiveDate)
    .cashElections(cashElections)
    .newInstrument(newInstrument)
    .carryRelationships(carryRelationships)
    .parValuePropertyKey(parValuePropertyKey)
    .previousParValue(previousParValue)
    .newParValue(newParValue)
    .parValueCurrency(parValueCurrency);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)