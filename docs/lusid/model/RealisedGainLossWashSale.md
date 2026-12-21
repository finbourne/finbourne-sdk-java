# com.finbourne.sdk.services.lusid.model.RealisedGainLossWashSale
classname RealisedGainLossWashSale
The US wash sale figures the engine worked for a realised-gain/loss leg of a portfolio elected into the  UsWashSales loss deferral regime: the loss disallowed and the loss that stands, the tax cost and the tax gain  or loss, whether the figures can still change, and the parts of the leg with their holding period and the  shares that replaced them. The leg's own cost and realised figures are the book figures and are not changed.  All amounts are in the portfolio currency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**disallowedLoss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**allowedLoss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**adjustmentReleased** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**taxCost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**taxGainLoss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**status** | **String** | Available values: Final, Provisional. | [optional] [default to String]
**parts** | [**List&lt;RealisedGainLossWashSalePart&gt;**](RealisedGainLossWashSalePart.md) |  | [optional] [default to List<RealisedGainLossWashSalePart>]

```java
import com.finbourne.sdk.services.lusid.model.RealisedGainLossWashSale;
import java.util.*;
import java.lang.System;
import java.net.URI;

CurrencyAndAmount disallowedLoss = new CurrencyAndAmount();
CurrencyAndAmount allowedLoss = new CurrencyAndAmount();
CurrencyAndAmount adjustmentReleased = new CurrencyAndAmount();
CurrencyAndAmount taxCost = new CurrencyAndAmount();
CurrencyAndAmount taxGainLoss = new CurrencyAndAmount();
@javax.annotation.Nullable String status = "example status";
@javax.annotation.Nullable List<RealisedGainLossWashSalePart> parts = new List<RealisedGainLossWashSalePart>();


RealisedGainLossWashSale realisedGainLossWashSaleInstance = new RealisedGainLossWashSale()
    .disallowedLoss(disallowedLoss)
    .allowedLoss(allowedLoss)
    .adjustmentReleased(adjustmentReleased)
    .taxCost(taxCost)
    .taxGainLoss(taxGainLoss)
    .status(status)
    .parts(parts);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)