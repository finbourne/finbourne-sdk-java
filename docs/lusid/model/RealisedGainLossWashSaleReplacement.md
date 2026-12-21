# com.finbourne.sdk.services.lusid.model.RealisedGainLossWashSaleReplacement
classname RealisedGainLossWashSaleReplacement
The shares of one acquisition that replaced shares sold at a loss under the US wash sale rule, and the loss  moved into them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**washSaleId** | **String** |  | [optional] [default to String]
**transactionId** | **String** |  | [optional] [default to String]
**taxLotId** | **String** |  | [optional] [default to String]
**acquisitionDate** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**daysFromDisposal** | **Integer** |  | [optional] [default to Integer]
**units** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**disallowedLoss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**adjustedHoldingStartDate** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.lusid.model.RealisedGainLossWashSaleReplacement;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String washSaleId = "example washSaleId";
@javax.annotation.Nullable String transactionId = "example transactionId";
@javax.annotation.Nullable String taxLotId = "example taxLotId";
OffsetDateTime acquisitionDate = OffsetDateTime.now();
Integer daysFromDisposal = new Integer("100.00");
java.math.BigDecimal units = new java.math.BigDecimal("100.00");
CurrencyAndAmount disallowedLoss = new CurrencyAndAmount();
OffsetDateTime adjustedHoldingStartDate = OffsetDateTime.now();


RealisedGainLossWashSaleReplacement realisedGainLossWashSaleReplacementInstance = new RealisedGainLossWashSaleReplacement()
    .washSaleId(washSaleId)
    .transactionId(transactionId)
    .taxLotId(taxLotId)
    .acquisitionDate(acquisitionDate)
    .daysFromDisposal(daysFromDisposal)
    .units(units)
    .disallowedLoss(disallowedLoss)
    .adjustedHoldingStartDate(adjustedHoldingStartDate);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)