# com.finbourne.sdk.services.lusid.model.PortfolioHoldingWashSale
classname PortfolioHoldingWashSale
What a holding of a portfolio elected into the UsWashSales loss deferral regime carries for tax beside its  book figures: the disallowed losses sitting in its shares, its tax cost, and the date the holding period of  those shares runs from. The holding's own cost and purchase date are not changed. All amounts are in the  portfolio currency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**adjustment** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**taxCost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**adjustedUnits** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**adjustedHoldingStartDate** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.lusid.model.PortfolioHoldingWashSale;
import java.util.*;
import java.lang.System;
import java.net.URI;

CurrencyAndAmount adjustment = new CurrencyAndAmount();
CurrencyAndAmount taxCost = new CurrencyAndAmount();
java.math.BigDecimal adjustedUnits = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable OffsetDateTime adjustedHoldingStartDate = OffsetDateTime.now();


PortfolioHoldingWashSale portfolioHoldingWashSaleInstance = new PortfolioHoldingWashSale()
    .adjustment(adjustment)
    .taxCost(taxCost)
    .adjustedUnits(adjustedUnits)
    .adjustedHoldingStartDate(adjustedHoldingStartDate);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)