# com.finbourne.sdk.services.lusid.model.WithholdingTaxDeMinimisCutOff
classname WithholdingTaxDeMinimisCutOff

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**relationalDatasetDefinitionId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**fund** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**taxMarket** | **String** | The tax market the cut-off applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every tax market. | [optional] [default to String]
**instrumentType** | **String** | The instrument type the cut-off applies to: the LUSID instrument type of the instrument that paid the income. It is compared exactly and case-sensitively. Omitted for a cut-off that applies to every instrument type. | [optional] [default to String]
**effectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) | The effective datetime from which the cut-off applies. | [default to OffsetDateTime]
**cutOffAmount** | **java.math.BigDecimal** | The cut-off amount, in the base currency of the claim&#39;s fund. A withholding tax reclaim claim is de minimis when its outstanding amount, in base currency at the trade-date rate, is at or below this amount. It must not be negative. At zero, no claim with an amount outstanding is de minimis. | [default to java.math.BigDecimal]
**effectiveAtEntered** | **String** | The effectiveAt datetime as entered when the DataPoint was created. | [default to String]
**dataPointVersion** | [**DataPointVersion**](DataPointVersion.md) |  | [optional] [default to DataPointVersion]

```java
import com.finbourne.sdk.services.lusid.model.WithholdingTaxDeMinimisCutOff;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId relationalDatasetDefinitionId = new ResourceId();
ResourceId fund = new ResourceId();
@javax.annotation.Nullable String taxMarket = "example taxMarket";
@javax.annotation.Nullable String instrumentType = "example instrumentType";
OffsetDateTime effectiveAt = OffsetDateTime.now();
java.math.BigDecimal cutOffAmount = new java.math.BigDecimal("100.00");
String effectiveAtEntered = "example effectiveAtEntered";
DataPointVersion dataPointVersion = new DataPointVersion();


WithholdingTaxDeMinimisCutOff withholdingTaxDeMinimisCutOffInstance = new WithholdingTaxDeMinimisCutOff()
    .relationalDatasetDefinitionId(relationalDatasetDefinitionId)
    .fund(fund)
    .taxMarket(taxMarket)
    .instrumentType(instrumentType)
    .effectiveAt(effectiveAt)
    .cutOffAmount(cutOffAmount)
    .effectiveAtEntered(effectiveAtEntered)
    .dataPointVersion(dataPointVersion);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)