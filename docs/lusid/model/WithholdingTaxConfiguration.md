# com.finbourne.sdk.services.lusid.model.WithholdingTaxConfiguration
classname WithholdingTaxConfiguration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | [**URI**](URI.md) | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] [default to URI]
**id** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**anomalyDataset** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**mainDataset** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**sourcePriority** | **List&lt;String&gt;** | The rule sources in priority order, most preferred first. Optional: a single-source customer configures none and loads its rate rows without a ruleSource, in which case no source filter is applied and specificity alone decides. | [optional] [default to List<String>]
**valueSources** | [**List&lt;WithholdingTaxValueSource&gt;**](WithholdingTaxValueSource.md) | One declaration per customer-defined matching dimension across both datasets, naming where the engine reads that dimension&#39;s value from. A dataset column name cannot imply a storage location, so a declaration is required for every customer dimension: an unmapped dimension is never supplied by the matching request, so no row ever matches on it and the customer silently gets a broader rate than they configured. No declaration is required for taxCountry or profileType, which the engine fills from the waterfall, nor for ruleSource, which is compared against SourcePriority. | [optional] [default to List<WithholdingTaxValueSource>]
**version** | [**Version**](Version.md) |  | [optional] [default to Version]
**claimDeadlineDataset** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**defaultReviewTeam** | **String** | The team that owns a new withholding tax reclaim review. Optional. A team is a label of at most 64 characters. It starts with a letter or a digit, and after that it has only letters, digits, single spaces and the characters &amp; . _ - ( ). A letter or a digit can carry combining marks, such as an accent written as a separate mark. A name cannot end with a space, and characters above U+FFFF are not accepted. | [optional] [default to String]
**otherReviewTeams** | **List&lt;String&gt;** | The other teams that a withholding tax reclaim review can be assigned to. Optional, and at most 50. Each name keeps the rules of the default review team&#39;s name. They need a default review team, and no team may appear twice across the two, whatever the case of its letters or the form of its accents. | [optional] [default to List<String>]
**deMinimisCutOffDataset** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.sdk.services.lusid.model.WithholdingTaxConfiguration;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable URI href = URI.create("http://example.com/href");
ResourceId id = new ResourceId();
ResourceId anomalyDataset = new ResourceId();
ResourceId mainDataset = new ResourceId();
@javax.annotation.Nullable List<String> sourcePriority = new List<String>();
@javax.annotation.Nullable List<WithholdingTaxValueSource> valueSources = new List<WithholdingTaxValueSource>();
Version version = new Version();
ResourceId claimDeadlineDataset = new ResourceId();
@javax.annotation.Nullable String defaultReviewTeam = "example defaultReviewTeam";
@javax.annotation.Nullable List<String> otherReviewTeams = new List<String>();
ResourceId deMinimisCutOffDataset = new ResourceId();
@javax.annotation.Nullable List<Link> links = new List<Link>();


WithholdingTaxConfiguration withholdingTaxConfigurationInstance = new WithholdingTaxConfiguration()
    .href(href)
    .id(id)
    .anomalyDataset(anomalyDataset)
    .mainDataset(mainDataset)
    .sourcePriority(sourcePriority)
    .valueSources(valueSources)
    .version(version)
    .claimDeadlineDataset(claimDeadlineDataset)
    .defaultReviewTeam(defaultReviewTeam)
    .otherReviewTeams(otherReviewTeams)
    .deMinimisCutOffDataset(deMinimisCutOffDataset)
    .links(links);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)