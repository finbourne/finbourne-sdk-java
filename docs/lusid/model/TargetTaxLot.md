# com.finbourne.sdk.services.lusid.model.TargetTaxLot
classname TargetTaxLot
Used to specify holdings target amounts at the tax-lot level

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**units** | **java.math.BigDecimal** | The number of units of the instrument in this tax-lot. | [default to java.math.BigDecimal]
**cost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**portfolioCost** | **java.math.BigDecimal** | The total cost of the tax-lot in the transaction portfolio&#39;s base currency. | [optional] [default to java.math.BigDecimal]
**price** | **java.math.BigDecimal** | The purchase price of each unit of the instrument held in this tax-lot. This forms part of the unique key required for multiple tax-lots. | [optional] [default to java.math.BigDecimal]
**purchaseDate** | [**OffsetDateTime**](OffsetDateTime.md) | The purchase date of this tax-lot. This forms part of the unique key required for multiple tax-lots. | [optional] [default to OffsetDateTime]
**settlementDate** | [**OffsetDateTime**](OffsetDateTime.md) | The settlement date of the tax-lot&#39;s opening transaction. | [optional] [default to OffsetDateTime]
**notionalCost** | **java.math.BigDecimal** | The notional cost of the tax-lot&#39;s opening transaction. | [optional] [default to java.math.BigDecimal]
**variationMargin** | **java.math.BigDecimal** | The variation margin of the tax-lot&#39;s opening transaction. | [optional] [default to java.math.BigDecimal]
**variationMarginPortfolioCcy** | **java.math.BigDecimal** | The variation margin in portfolio currency of the tax-lot&#39;s opening transaction. | [optional] [default to java.math.BigDecimal]
**amortisedCost** | **java.math.BigDecimal** | The amortised cost of the tax-lot in the settlement currency, for example a supplied amortised cost at migration. If supplied, this value seeds the tax-lot&#39;s amortised cost at the adjustment date and amortisation continues forward from it; if not supplied, the amortised cost defaults to the cost of the tax-lot. | [optional] [default to java.math.BigDecimal]
**currentFace** | **java.math.BigDecimal** | The current face of the tax-lot, i.e. its outstanding notional after any reduction by the instrument&#39;s pool factor. If supplied, this value seeds the tax-lot&#39;s current face, so that later paydowns on an asset-backed instrument reduce the cost against it; if not supplied, a tax-lot that already has a current face keeps its pool factor as its units change. | [optional] [default to java.math.BigDecimal]
**chargeableGainsTakeOn** | [**ChargeableGainsTakeOn**](ChargeableGainsTakeOn.md) |  | [optional] [default to ChargeableGainsTakeOn]
**variationMarginAccrued** | **java.math.BigDecimal** | The accrued interest already settled through variation margin on the tax-lot, in the settlement currency. | [optional] [default to java.math.BigDecimal]
**variationMarginAccruedPortfolioCcy** | **java.math.BigDecimal** | The accrued interest already settled through variation margin on the tax-lot, in the portfolio currency. | [optional] [default to java.math.BigDecimal]
**balance** | **java.math.BigDecimal** | The balance of the tax-lot in the settlement currency. Only used for a position in a FlexibleDeposit or a standalone FlexibleLoan, where the balance of the tax-lot is set, or adjusted, to this value. If populated for any other instrument, the value is ignored. | [optional] [default to java.math.BigDecimal]
**accruedInterest** | **java.math.BigDecimal** | The accrued interest of the tax-lot at the start of the effective date, in the settlement currency. Only used for a position in a FlexibleDeposit or a standalone FlexibleLoan, where the accrued interest of the tax-lot is set, or adjusted, to this value. If populated for any other instrument, the value is ignored. | [optional] [default to java.math.BigDecimal]
**suppliedEffectiveYield** | **java.math.BigDecimal** | The effective yield of the tax-lot, as an annual rate compounded on the bond&#39;s coupon frequency, for example 0.05 for 5%. If supplied, the tax-lot&#39;s cost is amortised at this yield from the adjustment date forward, in place of the yield LUSID solves, and any balance the yield leaves is recognised on the date the amortisation runs to; if not supplied, a tax-lot that already has a supplied effective yield keeps it. A yield supplied before a call or put date the tax-lot is amortised to ends with that date, after which the cost is amortised at the yield LUSID solves unless a yield is supplied on or after that date; a yield supplied on or after that date, whether or not its value has changed, is used from the day after it is supplied towards the next call, put or maturity. A valuation on the date of an adjustment that carries a yield reports no amortisation diagnostics for the tax-lot, because the tax-lot is stated on that date; this shows on a call or put date where the yield is restated, on the date a corrected yield arrives and on a take-on date. | [optional] [default to java.math.BigDecimal]
**washSaleTakeOn** | [**WashSaleTakeOn**](WashSaleTakeOn.md) |  | [optional] [default to WashSaleTakeOn]

```java
import com.finbourne.sdk.services.lusid.model.TargetTaxLot;
import java.util.*;
import java.lang.System;
import java.net.URI;

java.math.BigDecimal units = new java.math.BigDecimal("100.00");
CurrencyAndAmount cost = new CurrencyAndAmount();
@javax.annotation.Nullable java.math.BigDecimal portfolioCost = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal price = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable OffsetDateTime purchaseDate = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime settlementDate = OffsetDateTime.now();
@javax.annotation.Nullable java.math.BigDecimal notionalCost = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal variationMargin = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal variationMarginPortfolioCcy = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal amortisedCost = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal currentFace = new java.math.BigDecimal("100.00");
ChargeableGainsTakeOn chargeableGainsTakeOn = new ChargeableGainsTakeOn();
@javax.annotation.Nullable java.math.BigDecimal variationMarginAccrued = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal variationMarginAccruedPortfolioCcy = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal balance = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal accruedInterest = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal suppliedEffectiveYield = new java.math.BigDecimal("100.00");
WashSaleTakeOn washSaleTakeOn = new WashSaleTakeOn();


TargetTaxLot targetTaxLotInstance = new TargetTaxLot()
    .units(units)
    .cost(cost)
    .portfolioCost(portfolioCost)
    .price(price)
    .purchaseDate(purchaseDate)
    .settlementDate(settlementDate)
    .notionalCost(notionalCost)
    .variationMargin(variationMargin)
    .variationMarginPortfolioCcy(variationMarginPortfolioCcy)
    .amortisedCost(amortisedCost)
    .currentFace(currentFace)
    .chargeableGainsTakeOn(chargeableGainsTakeOn)
    .variationMarginAccrued(variationMarginAccrued)
    .variationMarginAccruedPortfolioCcy(variationMarginAccruedPortfolioCcy)
    .balance(balance)
    .accruedInterest(accruedInterest)
    .suppliedEffectiveYield(suppliedEffectiveYield)
    .washSaleTakeOn(washSaleTakeOn);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)