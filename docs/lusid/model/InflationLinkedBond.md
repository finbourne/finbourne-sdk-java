# com.finbourne.sdk.services.lusid.model.InflationLinkedBond
classname InflationLinkedBond
Inflation Linked Bond.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instrumentType** | **String** | Available values: QuotedSecurity, InterestRateSwap, FxForward, Future, ExoticInstrument, FxOption, CreditDefaultSwap, InterestRateSwaption, Bond, EquityOption, FixedLeg, FloatingLeg, BespokeCashFlowsLeg, Unknown, TermDeposit, ContractForDifference, EquitySwap, CashPerpetual, CapFloor, CashSettled, CdsIndex, Basket, FundingLeg, FxSwap, ForwardRateAgreement, SimpleInstrument, Repo, Equity, ExchangeTradedOption, ReferenceInstrument, ComplexBond, InflationLinkedBond, InflationSwap, SimpleCashFlowLoan, TotalReturnSwap, InflationLeg, FundShareClass, FlexibleLoan, UnsettledCash, Cash, MasteredInstrument, LoanFacility, FlexibleDeposit, FlexibleRepo, ToBeAnnounced, VolatilitySwap, ToBeAnnouncedOption, CommodityForward, BondOption, CdsOption, CommodityCalendarSwap, BondForward, PreferredShare, CapitalInterest, WholeLoanFacility, StripBond. | [default to String]
**startDate** | [**OffsetDateTime**](OffsetDateTime.md) | The start date of the bond. | [default to OffsetDateTime]
**maturityDate** | [**OffsetDateTime**](OffsetDateTime.md) | The final maturity date of the instrument. This means the last date on which the instruments makes a payment of any amount.  For the avoidance of doubt, that is not necessarily prior to its last sensitivity date for the purposes of risk; e.g. instruments such as  Constant Maturity Swaps (CMS) often have sensitivities to rates that may well be observed or set prior to the maturity date, but refer to a termination date beyond it. | [default to OffsetDateTime]
**flowConventions** | [**FlowConventions**](FlowConventions.md) |  | [default to FlowConventions]
**inflationIndexConventions** | [**InflationIndexConventions**](InflationIndexConventions.md) |  | [default to InflationIndexConventions]
**couponRate** | **java.math.BigDecimal** | Simple coupon rate. | [default to java.math.BigDecimal]
**identifiers** | **Map&lt;String, String&gt;** | External market codes and identifiers for the bond, e.g. ISIN. | [optional] [default to Map<String, String>]
**baseCPI** | **java.math.BigDecimal** | BaseCPI value. This is optional, if not provided the BaseCPI value will be calculated from the BaseCPIDate,  if that too is not present the StartDate will be used.                If provided then this value will always set the BaseCPI on this bond.                The BaseCPI of an inflation linked bond is calculated using the following logic:  - If a BaseCPI value is provided, this is used.  - Otherwise, if BaseCPIDate is provided, the CPI for this date is calculated and used.  - Otherwise, the CPI for the StartDate is calculated and used.                Note that if both BaseCPI and BaseCPIDate are set, the BaseCPI value will be used and the BaseCPIDate  will be ignored but can still be added for informative purposes.                Some bonds are issued with a BaseCPI date that does not correspond to the StartDate CPI value, in this  case the value should be provided here or with the BaseCPIDate.                Not used for a Quarterly bond: its index ratio chains from the quarter of StartDate, so this value is accepted and has no effect. | [optional] [default to java.math.BigDecimal]
**baseCPIDate** | [**OffsetDateTime**](OffsetDateTime.md) | BaseCPIDate. This is optional. Gives the date that the BaseCPI is calculated for.                Note this is an un-lagged date (similar to StartDate) so the Bond ObservationLag will  be applied to this date when calculating the CPI.                The BaseCPI of an inflation linked bond is calculated using the following logic:  - If a BaseCPI value is provided, this is used.  - Otherwise, if BaseCPIDate is provided, the CPI for this date is calculated and used.  - Otherwise, the CPI for the StartDate is calculated and used.                Note that if both BaseCPI and BaseCPIDate are set, the BaseCPI value will be used and the BaseCPIDate  will be ignored but can still be added for informative purposes.                Some bonds are issued with a BaseCPI date that does not correspond to the StartDate CPI value, in this  case the value should be provided here or with the actual BaseCPI.                Not used for a Quarterly bond: its index ratio chains from the quarter of StartDate, so this date is accepted and has no effect. | [optional] [default to OffsetDateTime]
**calculationType** | **String** | The calculation type applied to the bond coupon and principal amount.  The default CalculationType is &#x60;Standard&#x60;.  A Quarterly index ratio chains from the quarter of StartDate (index factor 100 at issue); BaseCPI and BaseCPIDate are not used.    Supported string (enumeration) values are: [Standard, Quarterly, Ratio, Brazil, StandardAccruedOnly, RatioAccruedOnly, StandardWithCappedAccruedInterest]. | [optional] [default to String]
**exDividendDays** | **Integer** | Number of Good Business Days before the next coupon payment, in which the bond goes ex-dividend. | [optional] [default to Integer]
**indexPrecision** | **Integer** | Number of decimal places used to round IndexRatio. This defaults to 5 if not set. | [optional] [default to Integer]
**principal** | **java.math.BigDecimal** | The face-value or principal for the bond at outset. | [default to java.math.BigDecimal]
**principalProtection** | **Boolean** | If true then the principal is protected in that the redemption amount will be at least the face value (Principal).  This is typically set to true for inflation linked bonds issued by the United States and France (for example).  This is typically set to false for inflation linked bonds issued by the United Kingdom (post 2005).  For other sovereigns this can vary from issue to issue.  If not set this property defaults to true.  This is sometimes referred to as Deflation protection or an inflation floor of 0%. | [optional] [default to Boolean]
**stubType** | **String** | StubType. Most Inflation linked bonds have a ShortFront stub type so this is the default, however in some cases  with a long front stub LongFront should be selected.  StubType Both is not supported for InflationLinkedBonds.    Supported string (enumeration) values are: [ShortFront, ShortBack, LongBack, LongFront, Both]. | [optional] [default to String]
**firstCouponPayDate** | [**OffsetDateTime**](OffsetDateTime.md) | Optional. The date on which the first coupon is paid. Set this date for an irregular first coupon period.  When SecondPeriodStartDate is not set, the first coupon period ends on the roll grid date nearest to this date, so a business day adjusted pay date stands for the grid date it was adjusted from.  The regular coupon periods roll forward from there.  Without a roll convention the coupon periods roll on the day of the month of the maturity date, or of the start date for a back stub. A date more than ten days from that grid is the grid date itself. | [optional] [default to OffsetDateTime]
**secondPeriodStartDate** | [**OffsetDateTime**](OffsetDateTime.md) | Optional. The date on which the second coupon period starts. This is also the accrual end date of the first coupon period.  The regular coupon periods roll forward from the roll grid date nearest to this date, so a business day adjusted date stands for the grid date it was adjusted from.  When the last coupon period is not given, a LongBack stub type gives a long last period; any other stub type gives a short last period when the dates are not tenor aligned.  Without a roll convention the coupon periods roll on the day of the month of the maturity date, or of the start date for a back stub. A date more than ten days from that grid is the grid date itself. | [optional] [default to OffsetDateTime]
**penultimateCouponPayDate** | [**OffsetDateTime**](OffsetDateTime.md) | Optional. The date on which the penultimate coupon is paid. Set this date for an irregular last coupon period.  When LastPeriodStartDate is not set, the last coupon period starts on the roll grid date nearest to this date, so a business day adjusted pay date stands for the grid date it was adjusted from.  Without a roll convention the coupon periods roll on the day of the month of the maturity date, or of the start date for a back stub. A date more than ten days from that grid is the grid date itself. | [optional] [default to OffsetDateTime]
**lastPeriodStartDate** | [**OffsetDateTime**](OffsetDateTime.md) | Optional. The date on which the last coupon period starts. This is also the accrual end date of the penultimate coupon period.  When the first coupon period is not given, the regular coupon periods roll backward from the roll grid date nearest to this date, so a business day adjusted date stands for the grid date it was adjusted from.  A LongFront stub type then gives a long first period; any other stub type gives a short first period when the dates are not tenor aligned.  Without a roll convention the coupon periods roll on the day of the month of the maturity date, or of the start date for a back stub. A date more than ten days from that grid is the grid date itself. | [optional] [default to OffsetDateTime]
**roundingConventions** | [**List&lt;RoundingConvention&gt;**](RoundingConvention.md) | Rounding conventions for analytics, if any. | [optional] [default to List<RoundingConvention>]
**tradingConventions** | [**TradingConventions**](TradingConventions.md) |  | [optional] [default to TradingConventions]
**originalIssuePrice** | **java.math.BigDecimal** | The price the bond was issued at. This is to be entered as a percentage of par, for example a value of 98.5 would represent 98.5%. | [optional] [default to java.math.BigDecimal]
**parPerUnit** | **java.math.BigDecimal** | Optional value used to scale accrued interest and coupon amounts only (not CleanPV), in addition to  currentNotional and units. If you do not set this field, the value is 1 and no amount changes.  A model that calculates the price from the cash flows, for example InflationForward, includes the scaled  coupons in the PV and thus in the CleanPV. The CleanPV exclusion applies to a quoted price. | [optional] [default to java.math.BigDecimal]
**timeZoneConventions** | [**TimeZoneConventions**](TimeZoneConventions.md) |  | [optional] [default to TimeZoneConventions]
**amortisationSchedule** | [**StepSchedule**](StepSchedule.md) |  | [optional] [default to StepSchedule]
**optionalitySchedules** | [**List&lt;OptionalitySchedule&gt;**](OptionalitySchedule.md) | Optional call and put schedules. Each schedule has an option type (Call or Put), an exercise type  (European or American) and one or more entries giving a date and a strike. The strike is a  percentage of par. A bond with a schedule reports the Call or Put feature and generates a voluntary  early redemption event for each entry.  A redemption pays the strike on the un-indexed face outstanding, multiplied by the index ratio on  the redemption date. The index ratio is floored at 1 where PrincipalProtection applies. The price is  filled in on the event once the redemption date has passed and the CPI fixing for it is available.  A price loaded on the event is the cash paid per unit and is not indexed.  The schedules do not change the valuation, yield or duration of the bond. | [optional] [default to List<OptionalitySchedule>]

```java
import com.finbourne.sdk.services.lusid.model.InflationLinkedBond;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime startDate = OffsetDateTime.now();
OffsetDateTime maturityDate = OffsetDateTime.now();
FlowConventions flowConventions = new FlowConventions();
InflationIndexConventions inflationIndexConventions = new InflationIndexConventions();
java.math.BigDecimal couponRate = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable Map<String, String> identifiers = new Map<String, String>();
@javax.annotation.Nullable java.math.BigDecimal baseCPI = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable OffsetDateTime baseCPIDate = OffsetDateTime.now();
@javax.annotation.Nullable String calculationType = "example calculationType";
@javax.annotation.Nullable Integer exDividendDays = new Integer("100.00");
Integer indexPrecision = new Integer("100.00");
java.math.BigDecimal principal = new java.math.BigDecimal("100.00");
Boolean principalProtection = true;
@javax.annotation.Nullable String stubType = "example stubType";
@javax.annotation.Nullable OffsetDateTime firstCouponPayDate = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime secondPeriodStartDate = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime penultimateCouponPayDate = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime lastPeriodStartDate = OffsetDateTime.now();
@javax.annotation.Nullable List<RoundingConvention> roundingConventions = new List<RoundingConvention>();
TradingConventions tradingConventions = new TradingConventions();
@javax.annotation.Nullable java.math.BigDecimal originalIssuePrice = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal parPerUnit = new java.math.BigDecimal("100.00");
TimeZoneConventions timeZoneConventions = new TimeZoneConventions();
StepSchedule amortisationSchedule = new StepSchedule();
@javax.annotation.Nullable List<OptionalitySchedule> optionalitySchedules = new List<OptionalitySchedule>();


InflationLinkedBond inflationLinkedBondInstance = new InflationLinkedBond()
    .startDate(startDate)
    .maturityDate(maturityDate)
    .flowConventions(flowConventions)
    .inflationIndexConventions(inflationIndexConventions)
    .couponRate(couponRate)
    .identifiers(identifiers)
    .baseCPI(baseCPI)
    .baseCPIDate(baseCPIDate)
    .calculationType(calculationType)
    .exDividendDays(exDividendDays)
    .indexPrecision(indexPrecision)
    .principal(principal)
    .principalProtection(principalProtection)
    .stubType(stubType)
    .firstCouponPayDate(firstCouponPayDate)
    .secondPeriodStartDate(secondPeriodStartDate)
    .penultimateCouponPayDate(penultimateCouponPayDate)
    .lastPeriodStartDate(lastPeriodStartDate)
    .roundingConventions(roundingConventions)
    .tradingConventions(tradingConventions)
    .originalIssuePrice(originalIssuePrice)
    .parPerUnit(parPerUnit)
    .timeZoneConventions(timeZoneConventions)
    .amortisationSchedule(amortisationSchedule)
    .optionalitySchedules(optionalitySchedules);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)