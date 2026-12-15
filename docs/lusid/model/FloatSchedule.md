# com.finbourne.sdk.services.lusid.model.FloatSchedule
classname FloatSchedule
Schedule for floating rate coupon payments.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scheduleType** | **String** | Available values: FixedSchedule, FloatSchedule, OptionalitySchedule, StepSchedule, Exercise, FxRateSchedule, FxLinkedNotionalSchedule, BondConversionSchedule, PikSchedule, CommodityCalendarSchedule, Invalid, CancelSchedule. | [default to String]
**startDate** | [**OffsetDateTime**](OffsetDateTime.md) | Date from which LUSID starts generating the payment schedule. | [optional] [default to OffsetDateTime]
**maturityDate** | [**OffsetDateTime**](OffsetDateTime.md) | Last date of the payment generation schedule. May not necessarily be the maturity date  of the underlying instrument (e.g. in case the instrument has multiple payment schedules). | [optional] [default to OffsetDateTime]
**flowConventions** | [**FlowConventions**](FlowConventions.md) |  | [optional] [default to FlowConventions]
**conventionName** | [**FlowConventionName**](FlowConventionName.md) |  | [optional] [default to FlowConventionName]
**exDividendDays** | **Integer** | Optional. Number of calendar days in the ex-dividend period.  If the settlement date falls in the ex-dividend period then the coupon paid is zero and the accrued interest is negative.  If set, this must be a non-negative number.  If not set, or set to 0, then there is no ex-dividend period.                NOTE: This field is deprecated.  If you wish to set the ExDividendDays on a bond, please use the ExDividendConfiguration. | [optional] [default to Integer]
**indexConventionName** | [**FlowConventionName**](FlowConventionName.md) |  | [optional] [default to FlowConventionName]
**indexConventions** | [**IndexConvention**](IndexConvention.md) |  | [optional] [default to IndexConvention]
**notional** | **java.math.BigDecimal** | Scaling factor, the quantity outstanding on which the rate will be paid. | [optional] [default to java.math.BigDecimal]
**paymentCurrency** | **String** | Payment currency. This does not have to be the same as the nominal bond or observation/reset currency. | [default to String]
**spread** | **java.math.BigDecimal** | Spread over floating rate given as a fraction. | [optional] [default to java.math.BigDecimal]
**stubType** | **String** | When a payment schedule doesn&#39;t have regular payment intervals just because of the  first and/or last coupons of the schedule, we call those irregular coupons stubs.  This configuration specifies what type of stub is used when building the schedule  Supported values are:  None &#x3D; this is a regular payment schedule with no stubs. DO NOT use it with irregular schedules or you will get incorrect and unexpected behaviour.  ShortFront &#x3D; this is an irregular payment schedule where only the first coupon is irregular, and covers a payment period that is shorter than the regular payment period.  ShortBack &#x3D; this is an irregular payment schedule where only the last coupon is irregular, and covers a payment period that is shorter than the regular payment period.  LongFront &#x3D; this is an irregular payment schedule where only the first coupon is irregular, and covers a payment period that is longer than the regular payment period.  LongBack &#x3D; this is an irregular payment schedule where only the last coupon is irregular, and covers a payment period that is longer than the regular payment period.  Both &#x3D; this is an irregular payment schedule where both the first and the last coupons are irregular, and the length of these periods is calculated based on the first coupon payment date that should have been explicitly set. | [optional] [default to String]
**firstCouponPayDate** | [**OffsetDateTime**](OffsetDateTime.md) | Optional. The date on which the first coupon is paid. Set this date for an irregular first coupon period.  When SecondPeriodStartDate is not set, the first coupon period ends on the roll grid date nearest to this date, so a business day adjusted pay date stands for the grid date it was adjusted from.  The regular coupon periods roll forward from there.  Without a roll convention the coupon periods roll on the day of the month of the maturity date, or of the start date for a back stub. A date more than ten days from that grid is the grid date itself. | [optional] [default to OffsetDateTime]
**secondPeriodStartDate** | [**OffsetDateTime**](OffsetDateTime.md) | Optional. The date on which the second coupon period starts. This is also the accrual end date of the first coupon period.  The regular coupon periods roll forward from the roll grid date nearest to this date, so a business day adjusted date stands for the grid date it was adjusted from.  When the last coupon period is not given, a LongBack stub type gives a long last period; any other stub type gives a short last period when the dates are not tenor aligned.  Without a roll convention the coupon periods roll on the day of the month of the maturity date, or of the start date for a back stub. A date more than ten days from that grid is the grid date itself. | [optional] [default to OffsetDateTime]
**penultimateCouponPayDate** | [**OffsetDateTime**](OffsetDateTime.md) | Optional. The date on which the penultimate coupon is paid. Set this date for an irregular last coupon period.  When LastPeriodStartDate is not set, the last coupon period starts on the roll grid date nearest to this date, so a business day adjusted pay date stands for the grid date it was adjusted from.  Without a roll convention the coupon periods roll on the day of the month of the maturity date, or of the start date for a back stub. A date more than ten days from that grid is the grid date itself. | [optional] [default to OffsetDateTime]
**lastPeriodStartDate** | [**OffsetDateTime**](OffsetDateTime.md) | Optional. The date on which the last coupon period starts. This is also the accrual end date of the penultimate coupon period.  When the first coupon period is not given, the regular coupon periods roll backward from the roll grid date nearest to this date, so a business day adjusted date stands for the grid date it was adjusted from.  A LongFront stub type then gives a long first period; any other stub type gives a short first period when the dates are not tenor aligned.  Without a roll convention the coupon periods roll on the day of the month of the maturity date, or of the start date for a back stub. A date more than ten days from that grid is the grid date itself. | [optional] [default to OffsetDateTime]
**exDividendConfiguration** | [**ExDividendConfiguration**](ExDividendConfiguration.md) |  | [optional] [default to ExDividendConfiguration]
**compounding** | [**Compounding**](Compounding.md) |  | [optional] [default to Compounding]
**resetConvention** | **String** | Control how resets are generated relative to payment convention(s).    Default value: InAdvance. Available values: InAdvance, InArrears. | [optional] [default to String]
**useAnnualisedDirectRates** | **Boolean** | Flag indicating whether to use daily updated annualised interest  rates for calculating the accrued interest. Defaults to false. | [optional] [default to Boolean]
**capRate** | **java.math.BigDecimal** | The maximum floating rate which a cashflow can accrue. | [optional] [default to java.math.BigDecimal]
**floorRate** | **java.math.BigDecimal** | The minimum floating rate which a cashflow can accrue. | [optional] [default to java.math.BigDecimal]
**scheduleId** | **String** | Optional: identifier for the Schedule. This is only used for Schedules on FlexibleDeposit instruments where the list of Schedules  on the instrument definition can be modified by upsert of a DepositRollEvent. | [optional] [default to String]
**couponDayCountSource** | **String** | Optional. The day count the coupon amount is calculated on. Supported values are:  Index &#x3D; the day count of the index conventions. This is the default.  Flow &#x3D; the day count of the flow conventions. The accrued interest is calculated on it too, unless the flow conventions set an accrual day count.  The day count of the index conventions governs fixing, forward projection and compounding whichever is chosen. Available values: Index, Flow. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.FloatSchedule;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime startDate = OffsetDateTime.now();
OffsetDateTime maturityDate = OffsetDateTime.now();
FlowConventions flowConventions = new FlowConventions();
FlowConventionName conventionName = new FlowConventionName();
@javax.annotation.Nullable Integer exDividendDays = new Integer("100.00");
FlowConventionName indexConventionName = new FlowConventionName();
IndexConvention indexConventions = new IndexConvention();
java.math.BigDecimal notional = new java.math.BigDecimal("100.00");
String paymentCurrency = "example paymentCurrency";
java.math.BigDecimal spread = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable String stubType = "example stubType";
@javax.annotation.Nullable OffsetDateTime firstCouponPayDate = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime secondPeriodStartDate = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime penultimateCouponPayDate = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime lastPeriodStartDate = OffsetDateTime.now();
ExDividendConfiguration exDividendConfiguration = new ExDividendConfiguration();
Compounding compounding = new Compounding();
@javax.annotation.Nullable String resetConvention = "example resetConvention";
Boolean useAnnualisedDirectRates = true;
@javax.annotation.Nullable java.math.BigDecimal capRate = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal floorRate = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable String scheduleId = "example scheduleId";
@javax.annotation.Nullable String couponDayCountSource = "example couponDayCountSource";


FloatSchedule floatScheduleInstance = new FloatSchedule()
    .startDate(startDate)
    .maturityDate(maturityDate)
    .flowConventions(flowConventions)
    .conventionName(conventionName)
    .exDividendDays(exDividendDays)
    .indexConventionName(indexConventionName)
    .indexConventions(indexConventions)
    .notional(notional)
    .paymentCurrency(paymentCurrency)
    .spread(spread)
    .stubType(stubType)
    .firstCouponPayDate(firstCouponPayDate)
    .secondPeriodStartDate(secondPeriodStartDate)
    .penultimateCouponPayDate(penultimateCouponPayDate)
    .lastPeriodStartDate(lastPeriodStartDate)
    .exDividendConfiguration(exDividendConfiguration)
    .compounding(compounding)
    .resetConvention(resetConvention)
    .useAnnualisedDirectRates(useAnnualisedDirectRates)
    .capRate(capRate)
    .floorRate(floorRate)
    .scheduleId(scheduleId)
    .couponDayCountSource(couponDayCountSource);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)