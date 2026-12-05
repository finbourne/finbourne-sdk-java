# com.finbourne.sdk.services.lusid.model.GetCustodianAccountsByPortfolioIdsResponse
classname GetCustodianAccountsByPortfolioIdsResponse
The response from getting Custodian Accounts by portfolio id.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**values** | [**Map&lt;String, List&lt;CustodianAccount&gt;&gt;**](List.md) | The Custodian Accounts of each requested portfolio that has at least one, keyed by the portfolio&#39;s {scope}/{code}. | [optional] [default to Map<String, List<CustodianAccount>>]
**failed** | [**Map&lt;String, ErrorDetail&gt;**](ErrorDetail.md) | The requested portfolios for which no Custodian Accounts are returned, keyed by the portfolio&#39;s {scope}/{code}, along with the nature of the failure. | [optional] [default to Map<String, ErrorDetail>]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.sdk.services.lusid.model.GetCustodianAccountsByPortfolioIdsResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable Map<String, List<CustodianAccount>> values = new Map<String, List<CustodianAccount>>();
@javax.annotation.Nullable Map<String, ErrorDetail> failed = new Map<String, ErrorDetail>();
@javax.annotation.Nullable List<Link> links = new List<Link>();


GetCustodianAccountsByPortfolioIdsResponse getCustodianAccountsByPortfolioIdsResponseInstance = new GetCustodianAccountsByPortfolioIdsResponse()
    .values(values)
    .failed(failed)
    .links(links);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)