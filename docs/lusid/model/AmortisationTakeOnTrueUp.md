# com.finbourne.sdk.services.lusid.model.AmortisationTakeOnTrueUp
classname AmortisationTakeOnTrueUp
The true-up a reference amortised cost for a tax lot, such as another system's at take-on, makes on its date:  LUSID's amortised cost for the lot less the reference.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**taxLotId** | **String** |  | [optional] [default to String]
**takeOnDate** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**units** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**amortisedCost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**referenceAmortisedCost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**trueUp** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**trueUpPortfolioCcy** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]

```java
import com.finbourne.sdk.services.lusid.model.AmortisationTakeOnTrueUp;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String taxLotId = "example taxLotId";
OffsetDateTime takeOnDate = OffsetDateTime.now();
java.math.BigDecimal units = new java.math.BigDecimal("100.00");
CurrencyAndAmount amortisedCost = new CurrencyAndAmount();
CurrencyAndAmount referenceAmortisedCost = new CurrencyAndAmount();
CurrencyAndAmount trueUp = new CurrencyAndAmount();
CurrencyAndAmount trueUpPortfolioCcy = new CurrencyAndAmount();


AmortisationTakeOnTrueUp amortisationTakeOnTrueUpInstance = new AmortisationTakeOnTrueUp()
    .taxLotId(taxLotId)
    .takeOnDate(takeOnDate)
    .units(units)
    .amortisedCost(amortisedCost)
    .referenceAmortisedCost(referenceAmortisedCost)
    .trueUp(trueUp)
    .trueUpPortfolioCcy(trueUpPortfolioCcy);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)