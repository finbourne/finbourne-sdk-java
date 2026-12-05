# com.finbourne.sdk.services.lusid.model.SweepBlocksRequest
classname SweepBlocksRequest
A request to sweep blocks, either those specified or all unswept blocks.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**blockIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) | The identifiers of the blocks to sweep. Required unless sweepAll is true, and must not be provided when it is. | [optional] [default to List<ResourceId>]
**sweepAll** | **Boolean** | When true, sweep all unswept blocks. It cannot be set to true when blockIds are set. | [optional] [default to Boolean]
**latestAllowableModificationTime** | **String** | Timestamp, cut label or tenor. A block can only be swept if it was created, and none of its executions or allocations were modified, at or before this time. A tenor is relative to the current time, for example &#39;1D&#39; means one day ago. A business day tenor, for example &#39;1BD&#39;, requires calendarId. A tenor cannot go back further than 1 January 1900. For more information on tenors, see [Specifying tenors in LUSID](https://support.lusid.com/docs/specifying-tenors-in-lusid) | [default to String]
**calendarId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]

```java
import com.finbourne.sdk.services.lusid.model.SweepBlocksRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable List<ResourceId> blockIds = new List<ResourceId>();
@javax.annotation.Nullable Boolean sweepAll = true;
String latestAllowableModificationTime = "example latestAllowableModificationTime";
ResourceId calendarId = new ResourceId();


SweepBlocksRequest sweepBlocksRequestInstance = new SweepBlocksRequest()
    .blockIds(blockIds)
    .sweepAll(sweepAll)
    .latestAllowableModificationTime(latestAllowableModificationTime)
    .calendarId(calendarId);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)