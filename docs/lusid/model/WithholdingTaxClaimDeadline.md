# com.finbourne.sdk.services.lusid.model.WithholdingTaxClaimDeadline
classname WithholdingTaxClaimDeadline

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**relationalDatasetDefinitionId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**fund** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**taxMarket** | **String** | The tax market the deadline applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. | [default to String]
**effectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) | The effective datetime of the deadline. The deadline applies to a claim whose pay date is on or after the UTC date of this datetime. | [default to OffsetDateTime]
**deadlineMonths** | **Integer** | A withholding tax reclaim claim expires this whole number of months after its pay date, or after the end of the calendar year of its pay date, as the deadline basis says. It is from 0 to 1200. | [default to Integer]
**deadlineBasis** | **String** | The date the months count from: PayDate, the pay date of the claim, or EndOfPayDateYear, the end of the calendar year of the pay date. Available values: PayDate, EndOfPayDateYear. | [default to String]
**effectiveAtEntered** | **String** | The effectiveAt datetime as entered when the DataPoint was created. | [default to String]
**dataPointVersion** | [**DataPointVersion**](DataPointVersion.md) |  | [optional] [default to DataPointVersion]

```java
import com.finbourne.sdk.services.lusid.model.WithholdingTaxClaimDeadline;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId relationalDatasetDefinitionId = new ResourceId();
ResourceId fund = new ResourceId();
String taxMarket = "example taxMarket";
OffsetDateTime effectiveAt = OffsetDateTime.now();
Integer deadlineMonths = new Integer("100.00");
String deadlineBasis = "example deadlineBasis";
String effectiveAtEntered = "example effectiveAtEntered";
DataPointVersion dataPointVersion = new DataPointVersion();


WithholdingTaxClaimDeadline withholdingTaxClaimDeadlineInstance = new WithholdingTaxClaimDeadline()
    .relationalDatasetDefinitionId(relationalDatasetDefinitionId)
    .fund(fund)
    .taxMarket(taxMarket)
    .effectiveAt(effectiveAt)
    .deadlineMonths(deadlineMonths)
    .deadlineBasis(deadlineBasis)
    .effectiveAtEntered(effectiveAtEntered)
    .dataPointVersion(dataPointVersion);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)