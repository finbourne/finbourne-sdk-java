# com.finbourne.sdk.services.lusid.model.VersionedResourceListOfOpenCloseMovementRecord
classname VersionedResourceListOfOpenCloseMovementRecord

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | [**Version**](Version.md) |  | [default to Version]
**values** | [**List&lt;OpenCloseMovementRecord&gt;**](OpenCloseMovementRecord.md) |  | [default to List<OpenCloseMovementRecord>]
**href** | [**URI**](URI.md) |  | [optional] [default to URI]
**nextPage** | **String** |  | [optional] [default to String]
**previousPage** | **String** |  | [optional] [default to String]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.sdk.services.lusid.model.VersionedResourceListOfOpenCloseMovementRecord;
import java.util.*;
import java.lang.System;
import java.net.URI;

Version version = new Version();
List<OpenCloseMovementRecord> values = new List<OpenCloseMovementRecord>();
@javax.annotation.Nullable URI href = URI.create("http://example.com/href");
@javax.annotation.Nullable String nextPage = "example nextPage";
@javax.annotation.Nullable String previousPage = "example previousPage";
@javax.annotation.Nullable List<Link> links = new List<Link>();


VersionedResourceListOfOpenCloseMovementRecord versionedResourceListOfOpenCloseMovementRecordInstance = new VersionedResourceListOfOpenCloseMovementRecord()
    .version(version)
    .values(values)
    .href(href)
    .nextPage(nextPage)
    .previousPage(previousPage)
    .links(links);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)