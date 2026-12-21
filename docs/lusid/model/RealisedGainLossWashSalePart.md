# com.finbourne.sdk.services.lusid.model.RealisedGainLossWashSalePart
classname RealisedGainLossWashSalePart
The shares of a realised-gain/loss leg that carried one wash sale adjustment and one holding period. A leg has  one part unless the tax lot it closed held shares that replaced an earlier loss beside shares that did not.  All amounts are in the portfolio currency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**units** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**proceeds** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**bookCost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**adjustmentReleased** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**releasedWashSaleId** | **String** |  | [optional] [default to String]
**taxCost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**disallowedLoss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**allowedLoss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**taxGainLoss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**adjustedHoldingStartDate** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**term** | **String** | Available values: Short, Long. | [optional] [default to String]
**status** | **String** | Available values: Final, Provisional. | [optional] [default to String]
**replacements** | [**List&lt;RealisedGainLossWashSaleReplacement&gt;**](RealisedGainLossWashSaleReplacement.md) |  | [optional] [default to List<RealisedGainLossWashSaleReplacement>]

```java
import com.finbourne.sdk.services.lusid.model.RealisedGainLossWashSalePart;
import java.util.*;
import java.lang.System;
import java.net.URI;

java.math.BigDecimal units = new java.math.BigDecimal("100.00");
CurrencyAndAmount proceeds = new CurrencyAndAmount();
CurrencyAndAmount bookCost = new CurrencyAndAmount();
CurrencyAndAmount adjustmentReleased = new CurrencyAndAmount();
@javax.annotation.Nullable String releasedWashSaleId = "example releasedWashSaleId";
CurrencyAndAmount taxCost = new CurrencyAndAmount();
CurrencyAndAmount disallowedLoss = new CurrencyAndAmount();
CurrencyAndAmount allowedLoss = new CurrencyAndAmount();
CurrencyAndAmount taxGainLoss = new CurrencyAndAmount();
OffsetDateTime adjustedHoldingStartDate = OffsetDateTime.now();
@javax.annotation.Nullable String term = "example term";
@javax.annotation.Nullable String status = "example status";
@javax.annotation.Nullable List<RealisedGainLossWashSaleReplacement> replacements = new List<RealisedGainLossWashSaleReplacement>();


RealisedGainLossWashSalePart realisedGainLossWashSalePartInstance = new RealisedGainLossWashSalePart()
    .units(units)
    .proceeds(proceeds)
    .bookCost(bookCost)
    .adjustmentReleased(adjustmentReleased)
    .releasedWashSaleId(releasedWashSaleId)
    .taxCost(taxCost)
    .disallowedLoss(disallowedLoss)
    .allowedLoss(allowedLoss)
    .taxGainLoss(taxGainLoss)
    .adjustedHoldingStartDate(adjustedHoldingStartDate)
    .term(term)
    .status(status)
    .replacements(replacements);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)