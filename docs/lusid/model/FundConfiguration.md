# com.finbourne.sdk.services.lusid.model.FundConfiguration
classname FundConfiguration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | [**URI**](URI.md) | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] [default to URI]
**id** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**displayName** | **String** | The name of the FundConfiguration. | [optional] [default to String]
**description** | **String** | A description for the FundConfiguration. | [optional] [default to String]
**dealingFilters** | [**List&lt;ComponentFilter&gt;**](ComponentFilter.md) | The set of filters used to decide which JE lines are included in the dealing. | [optional] [default to List<ComponentFilter>]
**pnlFilters** | [**List&lt;ComponentFilter&gt;**](ComponentFilter.md) | The set of filters used to decide which JE lines are included in the PnL. | [optional] [default to List<ComponentFilter>]
**backOutFilters** | [**List&lt;ComponentFilter&gt;**](ComponentFilter.md) | The set of filters used to decide which JE lines are included in the back outs. | [optional] [default to List<ComponentFilter>]
**externalFeeFilters** | [**List&lt;ExternalFeeComponentFilter&gt;**](ExternalFeeComponentFilter.md) | The set of filters used to decide which JE lines are used for inputting fees from an external source. | [optional] [default to List<ExternalFeeComponentFilter>]
**properties** | [**Map&lt;String, Property&gt;**](Property.md) | A set of properties for the Fund Configuration. | [optional] [default to Map<String, Property>]
**version** | [**Version**](Version.md) |  | [optional] [default to Version]
**bucketSets** | [**List&lt;BucketSetDefinition&gt;**](BucketSetDefinition.md) | The ordered set of component bucket set definitions for this fund configuration. Each bucket set defines how JE lines are grouped into buckets at VP finalisation. A change is refused while a Fee of a Fund that uses this fund configuration reads a bucket the change would remove, or would have it read from another bucket set. | [optional] [default to List<BucketSetDefinition>]
**apportionmentBucketSet** | **String** | The code of the bucket set definition within this fund configuration that is designated as the apportionment bucket set. Must reference a BucketSetDefinition code within the BucketSets collection. Required when the fund configuration has bucket sets. | [optional] [default to String]
**apportionmentMethodProperty** | [**ApportionmentMethodProperty**](ApportionmentMethodProperty.md) |  | [optional] [default to ApportionmentMethodProperty]
**partnershipAccounting** | [**PartnershipAccountingConfiguration**](PartnershipAccountingConfiguration.md) |  | [optional] [default to PartnershipAccountingConfiguration]
**fundTerms** | [**FundTerms**](FundTerms.md) |  | [optional] [default to FundTerms]
**closings** | [**List&lt;FundClosing&gt;**](FundClosing.md) | The register of fund closings (first close, subsequent closes, final close) for partnership funds using this configuration. | [optional] [default to List<FundClosing>]
**splitMappings** | [**List&lt;SplitMapping&gt;**](SplitMapping.md) | How transactions are split into price components, by transaction class. Each mapping names the transaction classes it applies to, the bucket set whose per-unit values give the rates, and the buckets to split out. A transaction whose type requests a split but whose class has no mapping is not split. | [optional] [default to List<SplitMapping>]
**bucketSetMappings** | **Map&lt;String, String&gt;** | Maps a usage that LUSID knows, for example UKCorporationTax, to the code of the bucket set on this FundConfiguration that serves it. | [optional] [default to Map<String, String>]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.sdk.services.lusid.model.FundConfiguration;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable URI href = URI.create("http://example.com/href");
ResourceId id = new ResourceId();
@javax.annotation.Nullable String displayName = "example displayName";
@javax.annotation.Nullable String description = "example description";
@javax.annotation.Nullable List<ComponentFilter> dealingFilters = new List<ComponentFilter>();
@javax.annotation.Nullable List<ComponentFilter> pnlFilters = new List<ComponentFilter>();
@javax.annotation.Nullable List<ComponentFilter> backOutFilters = new List<ComponentFilter>();
@javax.annotation.Nullable List<ExternalFeeComponentFilter> externalFeeFilters = new List<ExternalFeeComponentFilter>();
@javax.annotation.Nullable Map<String, Property> properties = new Map<String, Property>();
Version version = new Version();
@javax.annotation.Nullable List<BucketSetDefinition> bucketSets = new List<BucketSetDefinition>();
@javax.annotation.Nullable String apportionmentBucketSet = "example apportionmentBucketSet";
ApportionmentMethodProperty apportionmentMethodProperty = new ApportionmentMethodProperty();
PartnershipAccountingConfiguration partnershipAccounting = new PartnershipAccountingConfiguration();
FundTerms fundTerms = new FundTerms();
@javax.annotation.Nullable List<FundClosing> closings = new List<FundClosing>();
@javax.annotation.Nullable List<SplitMapping> splitMappings = new List<SplitMapping>();
@javax.annotation.Nullable Map<String, String> bucketSetMappings = new Map<String, String>();
@javax.annotation.Nullable List<Link> links = new List<Link>();


FundConfiguration fundConfigurationInstance = new FundConfiguration()
    .href(href)
    .id(id)
    .displayName(displayName)
    .description(description)
    .dealingFilters(dealingFilters)
    .pnlFilters(pnlFilters)
    .backOutFilters(backOutFilters)
    .externalFeeFilters(externalFeeFilters)
    .properties(properties)
    .version(version)
    .bucketSets(bucketSets)
    .apportionmentBucketSet(apportionmentBucketSet)
    .apportionmentMethodProperty(apportionmentMethodProperty)
    .partnershipAccounting(partnershipAccounting)
    .fundTerms(fundTerms)
    .closings(closings)
    .splitMappings(splitMappings)
    .bucketSetMappings(bucketSetMappings)
    .links(links);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)