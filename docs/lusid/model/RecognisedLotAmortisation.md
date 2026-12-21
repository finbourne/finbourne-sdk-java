# com.finbourne.sdk.services.lusid.model.RecognisedLotAmortisation
classname RecognisedLotAmortisation
The amortisation one tax lot recognised on a recognition date, on the units it held, in the holding currency and  in the portfolio currency at its cost rate, with the lot's acquisition date and the cost of those units.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**taxLotId** | **String** |  | [optional] [default to String]
**units** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**amortisation** | [**AmortisationComponents**](AmortisationComponents.md) |  | [optional] [default to AmortisationComponents]
**amortisationPortfolioCcy** | [**AmortisationComponents**](AmortisationComponents.md) |  | [optional] [default to AmortisationComponents]
**acquisitionDate** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**cost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**costPortfolioCcy** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]

```java
import com.finbourne.sdk.services.lusid.model.RecognisedLotAmortisation;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String taxLotId = "example taxLotId";
java.math.BigDecimal units = new java.math.BigDecimal("100.00");
AmortisationComponents amortisation = new AmortisationComponents();
AmortisationComponents amortisationPortfolioCcy = new AmortisationComponents();
OffsetDateTime acquisitionDate = OffsetDateTime.now();
CurrencyAndAmount cost = new CurrencyAndAmount();
CurrencyAndAmount costPortfolioCcy = new CurrencyAndAmount();


RecognisedLotAmortisation recognisedLotAmortisationInstance = new RecognisedLotAmortisation()
    .taxLotId(taxLotId)
    .units(units)
    .amortisation(amortisation)
    .amortisationPortfolioCcy(amortisationPortfolioCcy)
    .acquisitionDate(acquisitionDate)
    .cost(cost)
    .costPortfolioCcy(costPortfolioCcy);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)