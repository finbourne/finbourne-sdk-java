# com.finbourne.sdk.services.lusid.model.IncreaseInValueEvent
classname IncreaseInValueEvent
Increase in Value Event (INCR) — an increase in the face value of a single security, with the number of  securities in circulation unchanged. No cash is paid. The data on the event chooses its shape: with no new  instrument and no units ratio only the par value changes and nothing is booked; with a new instrument at  1 for 1 the holding moves to the new ISIN like for like; with a new instrument and a units ratio above  1 for 1 the holding is split onto the new ISIN.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instrumentEventType** | **String** | The Type of Event. Available values: TransitionEvent, InformationalEvent, OpenEvent, CloseEvent, StockSplitEvent, BondDefaultEvent, CashDividendEvent, AmortisationEvent, CashFlowEvent, ExerciseEvent, ResetEvent, TriggerEvent, RawVendorEvent, InformationalErrorEvent, BondCouponEvent, DividendReinvestmentEvent, AccumulationEvent, BondPrincipalEvent, DividendOptionEvent, MaturityEvent, FxForwardSettlementEvent, ExpiryEvent, ScripDividendEvent, StockDividendEvent, ReverseStockSplitEvent, CapitalDistributionEvent, SpinOffEvent, MergerEvent, FutureExpiryEvent, SwapCashFlowEvent, SwapPrincipalEvent, CreditPremiumCashFlowEvent, CdsCreditEvent, CdxCreditEvent, MbsCouponEvent, MbsPrincipalEvent, BonusIssueEvent, MbsPrincipalWriteOffEvent, MbsInterestDeferralEvent, MbsInterestShortfallEvent, TenderEvent, CallOnIntermediateSecuritiesEvent, IntermediateSecuritiesDistributionEvent, OptionExercisePhysicalEvent, OptionExerciseCashEvent, ProtectionPayoutCashFlowEvent, TermDepositInterestEvent, TermDepositPrincipalEvent, EarlyRedemptionEvent, FutureMarkToMarketEvent, AdjustGlobalCommitmentEvent, ContractInitialisationEvent, DrawdownEvent, LoanInterestRepaymentEvent, UpdateDepositAmountEvent, LoanPrincipalRepaymentEvent, DepositInterestPaymentEvent, DepositCloseEvent, LoanFacilityContractRolloverEvent, RepurchaseOfferEvent, RepoPartialClosureEvent, RepoCashFlowEvent, FlexibleRepoInterestPaymentEvent, FlexibleRepoCashFlowEvent, FlexibleRepoCollateralEvent, ConversionEvent, FlexibleRepoPartialClosureEvent, FlexibleRepoFullClosureEvent, CapletFloorletCashFlowEvent, EarlyCloseOutEvent, DepositRollEvent, ConsentEvent, DrawingEvent, CapitalGainsDistributionEvent, ExchangeOfferEvent, DutchAuctionEvent, WorthlessEvent, PutRedemptionEvent, LoanFacilityDelayedCompensationPaymentEvent, InterestPaymentEvent, PriorityIssueEvent, ClassActionEvent, BankruptcyEvent, LiquidationPaymentEvent, PartialDefeasanceEvent, SecurityWriteOffEvent, WarrantsExerciseEvent, PariPassuEvent, ChangeEvent, PikBondCouponEvent, PikBondCashCouponEvent, PikBondInterestCapitalisationEvent, PikBondPrincipalEvent, DelistingEvent, PikBondInterestEvent, CommodityForwardCashSettlementEvent, PaymentInKindEvent, CommodityForwardPhysicalSettlementEvent, CancelSwapEvent, BondOptionTerminationEvent, TerminationEvent, CommodityCalendarSwapCashFlowEvent, DepositSweepEvent, BondForwardCashSettlementEvent, BondForwardTerminationEvent, AmendCommitmentEvent, CapitalCallEvent, FundDistributionEvent, NavReportEvent, DividendSuspensionEvent, LoanInterestCapitalisationEvent, TotalReturnSwapCashFlowEvent, GlobalLoanFacilityReinitialisationEvent, InvestorLoanFacilityReinitialisationEvent, CapitalCallReceiptEvent, RecallableCapitalExpiryEvent, CapitalInterestTransferEvent, FacilityDrawEvent, FacilityRepaymentEvent, FacilityInterestEvent, FacilityCommitmentFeeEvent, InstalmentCallEvent, DepositInterestCapitalisationEvent, PartialRedemptionWithoutReductionOfNominalValueEvent, StripBondCashflowEvent, CapitalisationEvent, SharesPremiumDividendEvent, CashDistributionFromNonEligibleSecuritiesSalesEvent, InflationIndexationEvent, InterestPaymentWithPrincipalEvent, IncreaseInValueEvent, FlexibleRepoCollateralSubstitutionEvent, DecreaseInValueEvent, OddLotSalePurchaseEvent, FullCallEvent, PartialCallEvent, CashOnAccountEvent, InformationNoticeEvent, MbsMaturityEvent. | [default to String]
**effectiveDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date the new par value applies. Required when only the par value changes; optional otherwise. | [optional] [default to OffsetDateTime]
**announcementDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date the increase in value was announced. | [optional] [default to OffsetDateTime]
**previousParValue** | **java.math.BigDecimal** | The par value per share before the event. Recorded only: it books nothing and writes no property. | [optional] [default to java.math.BigDecimal]
**newParValue** | **java.math.BigDecimal** | The par value per share after the event. Recorded only: it books nothing and writes no property. | [optional] [default to java.math.BigDecimal]
**parValueCurrency** | **String** | The currency of both par values. | [optional] [default to String]
**recordDate** | [**OffsetDateTime**](OffsetDateTime.md) | The entitlement date where the holding moves to a new instrument at 1 for 1, when it is required.  Optional where the units ratio is above 1 for 1. Must be null when only the par value changes. | [optional] [default to OffsetDateTime]
**exDate** | [**OffsetDateTime**](OffsetDateTime.md) | The entitlement date where the units ratio is above 1 for 1, when it is required. Must be null otherwise. | [optional] [default to OffsetDateTime]
**paymentDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date the holder receives the units. Required with a units ratio; must be null when only the par  value changes. | [optional] [default to OffsetDateTime]
**newInstrument** | [**NewInstrument**](NewInstrument.md) |  | [optional] [default to NewInstrument]
**unitsRatio** | [**UnitsRatio**](UnitsRatio.md) |  | [optional] [default to UnitsRatio]
**parValuePropertyKey** | **String** | The key of the instrument property that holds the par value, for example Instrument/Ops/ParValue. It is  left out of the copy of the old instrument&#39;s properties, so the new instrument keeps its own value.  Required where the holding moves to a new instrument at 1 for 1; must be null otherwise. | [optional] [default to String]
**carryRelationships** | **String** | Whether, and in which direction, the old instrument&#39;s relationships are carried onto the new instrument  at 1 for 1: None, Outward or Both. When not supplied, the outward relationships are carried. Must be  null in every other shape. Available values: None, Outward, Both. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.IncreaseInValueEvent;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable OffsetDateTime effectiveDate = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime announcementDate = OffsetDateTime.now();
@javax.annotation.Nullable java.math.BigDecimal previousParValue = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal newParValue = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable String parValueCurrency = "example parValueCurrency";
@javax.annotation.Nullable OffsetDateTime recordDate = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime exDate = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime paymentDate = OffsetDateTime.now();
NewInstrument newInstrument = new NewInstrument();
UnitsRatio unitsRatio = new UnitsRatio();
@javax.annotation.Nullable String parValuePropertyKey = "example parValuePropertyKey";
@javax.annotation.Nullable String carryRelationships = "example carryRelationships";


IncreaseInValueEvent increaseInValueEventInstance = new IncreaseInValueEvent()
    .effectiveDate(effectiveDate)
    .announcementDate(announcementDate)
    .previousParValue(previousParValue)
    .newParValue(newParValue)
    .parValueCurrency(parValueCurrency)
    .recordDate(recordDate)
    .exDate(exDate)
    .paymentDate(paymentDate)
    .newInstrument(newInstrument)
    .unitsRatio(unitsRatio)
    .parValuePropertyKey(parValuePropertyKey)
    .carryRelationships(carryRelationships);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)