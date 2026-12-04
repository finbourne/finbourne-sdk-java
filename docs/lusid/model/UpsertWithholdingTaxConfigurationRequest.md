# com.finbourne.sdk.services.lusid.model.UpsertWithholdingTaxConfigurationRequest
classname UpsertWithholdingTaxConfigurationRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**anomalyDataset** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**mainDataset** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**sourcePriority** | **List&lt;String&gt;** | The rule sources in priority order, most preferred first. Optional: a single-source customer configures none and loads its rate rows without a ruleSource, in which case no source filter is applied and specificity alone decides. | [optional] [default to List<String>]
**valueSources** | [**List&lt;WithholdingTaxValueSource&gt;**](WithholdingTaxValueSource.md) | One declaration per customer-defined matching dimension across both datasets, naming where the engine reads that dimension&#39;s value from. A dataset column name cannot imply a storage location, so a declaration is required for every customer dimension: an unmapped dimension is never supplied by the matching request, so no row ever matches on it and the customer silently gets a broader rate than they configured. No declaration is required for taxCountry or profileType, which the engine fills from the waterfall, nor for ruleSource, which is compared against SourcePriority. | [optional] [default to List<WithholdingTaxValueSource>]
**claimDeadlineDataset** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]

```java
import com.finbourne.sdk.services.lusid.model.UpsertWithholdingTaxConfigurationRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId anomalyDataset = new ResourceId();
ResourceId mainDataset = new ResourceId();
@javax.annotation.Nullable List<String> sourcePriority = new List<String>();
@javax.annotation.Nullable List<WithholdingTaxValueSource> valueSources = new List<WithholdingTaxValueSource>();
ResourceId claimDeadlineDataset = new ResourceId();


UpsertWithholdingTaxConfigurationRequest upsertWithholdingTaxConfigurationRequestInstance = new UpsertWithholdingTaxConfigurationRequest()
    .anomalyDataset(anomalyDataset)
    .mainDataset(mainDataset)
    .sourcePriority(sourcePriority)
    .valueSources(valueSources)
    .claimDeadlineDataset(claimDeadlineDataset);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)