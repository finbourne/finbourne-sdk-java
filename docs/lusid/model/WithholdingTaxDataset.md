# com.finbourne.sdk.services.lusid.model.WithholdingTaxDataset
classname WithholdingTaxDataset

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | **String** | The scope of the relational dataset definition. | [default to String]
**code** | **String** | The code of the relational dataset definition. Together with the scope this uniquely identifies the definition. | [default to String]
**datasetType** | **String** | The kind of withholding tax dataset this is: Anomaly or Main for one of the two rate tables, DeMinimisCutOff for a de minimis cut-off dataset, or ClaimDeadline for a claim deadline dataset. Set when the dataset is created through a withholding tax dataset definitions endpoint and never changed afterwards. Available values: Anomaly, Main, DeMinimisCutOff, ClaimDeadline. | [optional] [default to String]
**dimensions** | [**List&lt;SeriesIdentifierField&gt;**](SeriesIdentifierField.md) | The customer-defined dimensions created on this dataset as series identifiers, as stored. A de minimis cut-off dataset and a claim deadline dataset have none. The fields that LUSID adds are not returned here; read the full field schema from the relational dataset definition at Href. | [default to List<SeriesIdentifierField>]
**href** | [**URI**](URI.md) | The specific Uri of the relational dataset definition. | [optional] [default to URI]
**version** | [**Version**](Version.md) |  | [optional] [default to Version]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.sdk.services.lusid.model.WithholdingTaxDataset;
import java.util.*;
import java.lang.System;
import java.net.URI;

String scope = "example scope";
String code = "example code";
@javax.annotation.Nullable String datasetType = "example datasetType";
List<SeriesIdentifierField> dimensions = new List<SeriesIdentifierField>();
@javax.annotation.Nullable URI href = URI.create("http://example.com/href");
Version version = new Version();
@javax.annotation.Nullable List<Link> links = new List<Link>();


WithholdingTaxDataset withholdingTaxDatasetInstance = new WithholdingTaxDataset()
    .scope(scope)
    .code(code)
    .datasetType(datasetType)
    .dimensions(dimensions)
    .href(href)
    .version(version)
    .links(links);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)