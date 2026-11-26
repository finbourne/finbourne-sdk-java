# com.finbourne.sdk.services.lusid.model.ReactivatedNavTypesResponse
classname ReactivatedNavTypesResponse
The response from reactivating NAV types on a fund. Contains the updated fund and, for each  reactivated follower, the number of valuation points finalised while the follower was dormant.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | [**URI**](URI.md) | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] [default to URI]
**fund** | [**Fund**](Fund.md) |  | [default to Fund]
**catchUpCounts** | [**List&lt;NavTypeCatchUp&gt;**](NavTypeCatchUp.md) | For each reactivated follower, the number of valuation points the leader finalised while the follower was dormant. Leaders are not included (they have no catch-up). | [optional] [default to List<NavTypeCatchUp>]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.sdk.services.lusid.model.ReactivatedNavTypesResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable URI href = URI.create("http://example.com/href");
Fund fund = new Fund();
@javax.annotation.Nullable List<NavTypeCatchUp> catchUpCounts = new List<NavTypeCatchUp>();
@javax.annotation.Nullable List<Link> links = new List<Link>();


ReactivatedNavTypesResponse reactivatedNavTypesResponseInstance = new ReactivatedNavTypesResponse()
    .href(href)
    .fund(fund)
    .catchUpCounts(catchUpCounts)
    .links(links);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)