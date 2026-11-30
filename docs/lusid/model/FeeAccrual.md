# com.finbourne.sdk.services.lusid.model.FeeAccrual
classname FeeAccrual

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) | The effective date for which the fee accrual has been calculated. | [default to OffsetDateTime]
**code** | **String** | The code of the fee for which the accrual has been calculated. | [default to String]
**name** | **String** | The name of the fee for which the accrual has been calculated. | [default to String]
**calculationBase** | **java.math.BigDecimal** | The basis the annual accrual derives from: the result of evaluating the fee&#39;s calculation base expression, or the configured annual amount for a fixed-amount fee. | [optional] [default to java.math.BigDecimal]
**amount** | **java.math.BigDecimal** | The result of applying the fee to the calculation base, and scaled down to a day. | [optional] [default to java.math.BigDecimal]
**previousAccrual** | **java.math.BigDecimal** | The previous valuation point&#39;s total accrual. | [optional] [default to java.math.BigDecimal]
**previousTotalAccrual** | **java.math.BigDecimal** | The previous valuation point&#39;s total accrual. | [optional] [default to java.math.BigDecimal]
**totalAccrual** | **java.math.BigDecimal** | The sum of the PreviousAccrual and Amount. | [optional] [default to java.math.BigDecimal]
**capPeriodAccrual** | **java.math.BigDecimal** | The amount accrued so far in the current fee year (from the fee&#39;s AnchorDate), in the fund currency, against which an annual FeeCap is assessed. | [optional] [default to java.math.BigDecimal]
**feeCapApplied** | **Boolean** | Whether the FeeCap reduced the amount accrued at this valuation point. | [optional] [default to Boolean]
**feeFloorApplied** | **Boolean** | Whether the FeeFloor raised the amount accrued at this valuation point. | [optional] [default to Boolean]
**isPayableDate** | **Boolean** | Whether the valuation point&#39;s window, from the day after the previous valuation point to this one, holds one of the fee&#39;s payable dates, set by its PayableFrequency and AnchorDate and rolled by its BusinessDayConvention. | [optional] [default to Boolean]
**payableDate** | [**OffsetDateTime**](OffsetDateTime.md) | The latest payable date of the fee in the valuation point&#39;s window, after business day adjustment. Null when the window holds no payable date. | [optional] [default to OffsetDateTime]
**payableAmount** | **java.math.BigDecimal** | The accrued balance that became payable at this valuation point: the previous valuation point&#39;s AccruedBalance plus the accrual through the end of the PayableDate, less what the fund&#39;s own transactions tagged with the fee&#39;s code in a Transaction/&lt;fund scope&gt;/FeeCode property deemed payable on or before it. Several payable dates in one window give one combined payable. Never negative: zero when the window holds no payable date, or when the balance due is not positive, as when tagged transactions already deemed more than was due. A share class&#39;s PayableAmount is its share of the fund&#39;s, apportioned by each class&#39;s balance due before deems, so the classes&#39; add up to the fund&#39;s. | [optional] [default to java.math.BigDecimal]
**accruedBalance** | **java.math.BigDecimal** | The amount accrued and not yet payable. It resets on a payable date, unlike TotalAccrual, and the total consideration of each of the fund&#39;s transactions in the valuation point&#39;s window tagged with the fee&#39;s code in a Transaction/&lt;fund scope&gt;/FeeCode property comes off it. A negative balance, from deeming more than was due, nets off later accruals before anything is payable again, as a prepaid fee does. | [optional] [default to java.math.BigDecimal]
**previousAccruedBalance** | **java.math.BigDecimal** | The previous valuation point&#39;s AccruedBalance. | [optional] [default to java.math.BigDecimal]
**calculationDetails** | [**FeeCalculationDetails**](FeeCalculationDetails.md) |  | [optional] [default to FeeCalculationDetails]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.sdk.services.lusid.model.FeeAccrual;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime effectiveAt = OffsetDateTime.now();
String code = "example code";
String name = "example name";
java.math.BigDecimal calculationBase = new java.math.BigDecimal("100.00");
java.math.BigDecimal amount = new java.math.BigDecimal("100.00");
java.math.BigDecimal previousAccrual = new java.math.BigDecimal("100.00");
java.math.BigDecimal previousTotalAccrual = new java.math.BigDecimal("100.00");
java.math.BigDecimal totalAccrual = new java.math.BigDecimal("100.00");
java.math.BigDecimal capPeriodAccrual = new java.math.BigDecimal("100.00");
Boolean feeCapApplied = true;
Boolean feeFloorApplied = true;
Boolean isPayableDate = true;
@javax.annotation.Nullable OffsetDateTime payableDate = OffsetDateTime.now();
java.math.BigDecimal payableAmount = new java.math.BigDecimal("100.00");
java.math.BigDecimal accruedBalance = new java.math.BigDecimal("100.00");
java.math.BigDecimal previousAccruedBalance = new java.math.BigDecimal("100.00");
FeeCalculationDetails calculationDetails = new FeeCalculationDetails();
@javax.annotation.Nullable List<Link> links = new List<Link>();


FeeAccrual feeAccrualInstance = new FeeAccrual()
    .effectiveAt(effectiveAt)
    .code(code)
    .name(name)
    .calculationBase(calculationBase)
    .amount(amount)
    .previousAccrual(previousAccrual)
    .previousTotalAccrual(previousTotalAccrual)
    .totalAccrual(totalAccrual)
    .capPeriodAccrual(capPeriodAccrual)
    .feeCapApplied(feeCapApplied)
    .feeFloorApplied(feeFloorApplied)
    .isPayableDate(isPayableDate)
    .payableDate(payableDate)
    .payableAmount(payableAmount)
    .accruedBalance(accruedBalance)
    .previousAccruedBalance(previousAccruedBalance)
    .calculationDetails(calculationDetails)
    .links(links);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)