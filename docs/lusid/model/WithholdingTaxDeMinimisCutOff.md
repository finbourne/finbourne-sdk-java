# com.finbourne.sdk.services.lusid.model.WithholdingTaxDeMinimisCutOff
classname WithholdingTaxDeMinimisCutOff

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**relationalDatasetDefinitionId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**portfolio** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**taxMarket** | **String** | The tax market the cut-off applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every tax market. | [optional] [default to String]
**instrumentType** | **String** | The instrument type the cut-off applies to: your own class of the instrument that paid the income, the same value as in your withholding tax rate datasets. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every instrument type. | [optional] [default to String]
**effectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) | The effective datetime from which the cut-off applies. | [default to OffsetDateTime]
**cutOffAmount** | **java.math.BigDecimal** | The cut-off amount, in the cut-off&#39;s base currency. A withholding tax reclaim claim is de minimis when its outstanding amount, in the base currency of its portfolio at the trade-date rate, is at or below this amount. It must not be negative. At zero, no claim with an amount outstanding is de minimis. | [default to java.math.BigDecimal]
**effectiveAtEntered** | **String** | The effectiveAt datetime as entered when the DataPoint was created. | [default to String]
**dataPointVersion** | [**DataPointVersion**](DataPointVersion.md) |  | [optional] [default to DataPointVersion]
**baseCurrency** | **String** | The base currency of the portfolios the cut-off applies to, which is the currency of the cut-off amount. The cut-off applies only to a portfolio with this base currency, and its amount is never converted. It is compared exactly and case-sensitively. | [default to String]

```java
import com.finbourne.sdk.services.lusid.model.WithholdingTaxDeMinimisCutOff;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId relationalDatasetDefinitionId = new ResourceId();
ResourceId portfolio = new ResourceId();
@javax.annotation.Nullable String taxMarket = "example taxMarket";
@javax.annotation.Nullable String instrumentType = "example instrumentType";
OffsetDateTime effectiveAt = OffsetDateTime.now();
java.math.BigDecimal cutOffAmount = new java.math.BigDecimal("100.00");
String effectiveAtEntered = "example effectiveAtEntered";
DataPointVersion dataPointVersion = new DataPointVersion();
String baseCurrency = "example baseCurrency";


WithholdingTaxDeMinimisCutOff withholdingTaxDeMinimisCutOffInstance = new WithholdingTaxDeMinimisCutOff()
    .relationalDatasetDefinitionId(relationalDatasetDefinitionId)
    .portfolio(portfolio)
    .taxMarket(taxMarket)
    .instrumentType(instrumentType)
    .effectiveAt(effectiveAt)
    .cutOffAmount(cutOffAmount)
    .effectiveAtEntered(effectiveAtEntered)
    .dataPointVersion(dataPointVersion)
    .baseCurrency(baseCurrency);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)