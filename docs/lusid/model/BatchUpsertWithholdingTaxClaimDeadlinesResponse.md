# com.finbourne.sdk.services.lusid.model.BatchUpsertWithholdingTaxClaimDeadlinesResponse
classname BatchUpsertWithholdingTaxClaimDeadlinesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**values** | [**Map&lt;String, WithholdingTaxClaimDeadline&gt;**](WithholdingTaxClaimDeadline.md) | A list of data points that were successfully upserted. | [default to Map<String, WithholdingTaxClaimDeadline>]
**failed** | [**Map&lt;String, ErrorDetail&gt;**](ErrorDetail.md) | A list of data points that failed to be upserted, along with the associated error message. | [optional] [default to Map<String, ErrorDetail>]
**href** | [**URI**](URI.md) | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] [default to URI]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.sdk.services.lusid.model.BatchUpsertWithholdingTaxClaimDeadlinesResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

Map<String, WithholdingTaxClaimDeadline> values = new Map<String, WithholdingTaxClaimDeadline>();
@javax.annotation.Nullable Map<String, ErrorDetail> failed = new Map<String, ErrorDetail>();
@javax.annotation.Nullable URI href = URI.create("http://example.com/href");
@javax.annotation.Nullable List<Link> links = new List<Link>();


BatchUpsertWithholdingTaxClaimDeadlinesResponse batchUpsertWithholdingTaxClaimDeadlinesResponseInstance = new BatchUpsertWithholdingTaxClaimDeadlinesResponse()
    .values(values)
    .failed(failed)
    .href(href)
    .links(links);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)