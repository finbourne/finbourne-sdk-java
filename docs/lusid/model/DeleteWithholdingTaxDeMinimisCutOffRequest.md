# com.finbourne.sdk.services.lusid.model.DeleteWithholdingTaxDeMinimisCutOffRequest
classname DeleteWithholdingTaxDeMinimisCutOffRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolio** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**taxMarket** | **String** | The tax market the cut-off applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every tax market. | [optional] [default to String]
**instrumentType** | **String** | The instrument type the cut-off applies to: your own class of the instrument that paid the income, the same value as in your withholding tax rate datasets. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every instrument type. | [optional] [default to String]
**effectiveAt** | **String** | The effective datetime or cut label from which the cut-off applies. With the portfolio, the tax market, the instrument type and the base currency it identifies the cut-off: a later effectiveAt for the same portfolio, tax market, instrument type and base currency supersedes it from then on. | [default to String]
**baseCurrency** | **String** | The base currency of the portfolios the cut-off applies to, which is the currency of the cut-off amount. The cut-off applies only to a portfolio with this base currency, and its amount is never converted. It is compared exactly and case-sensitively. | [default to String]

```java
import com.finbourne.sdk.services.lusid.model.DeleteWithholdingTaxDeMinimisCutOffRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId portfolio = new ResourceId();
@javax.annotation.Nullable String taxMarket = "example taxMarket";
@javax.annotation.Nullable String instrumentType = "example instrumentType";
String effectiveAt = "example effectiveAt";
String baseCurrency = "example baseCurrency";


DeleteWithholdingTaxDeMinimisCutOffRequest deleteWithholdingTaxDeMinimisCutOffRequestInstance = new DeleteWithholdingTaxDeMinimisCutOffRequest()
    .portfolio(portfolio)
    .taxMarket(taxMarket)
    .instrumentType(instrumentType)
    .effectiveAt(effectiveAt)
    .baseCurrency(baseCurrency);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)