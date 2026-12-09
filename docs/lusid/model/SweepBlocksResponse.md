# com.finbourne.sdk.services.lusid.model.SweepBlocksResponse
classname SweepBlocksResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**values** | [**List&lt;ResourceId&gt;**](ResourceId.md) | The identifiers of blocks which have been successfully swept. | [optional] [default to List<ResourceId>]
**failed** | [**Map&lt;String, ErrorDetail&gt;**](ErrorDetail.md) | The identifiers of blocks that could not be swept, along with the reasons. The errorDetails of each block has one entry for each reason, giving the type, scope and code of the entity the reason is about, the reason, and the value it refers to. | [optional] [default to Map<String, ErrorDetail>]

```java
import com.finbourne.sdk.services.lusid.model.SweepBlocksResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable List<ResourceId> values = new List<ResourceId>();
@javax.annotation.Nullable Map<String, ErrorDetail> failed = new Map<String, ErrorDetail>();


SweepBlocksResponse sweepBlocksResponseInstance = new SweepBlocksResponse()
    .values(values)
    .failed(failed);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)