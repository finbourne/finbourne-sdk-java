# com.finbourne.sdk.services.lusid.model.BuildTransactionsForPortfoliosRequest
classname BuildTransactionsForPortfoliosRequest
The request used to build transactions across a set of transaction portfolios.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolioIds** | [**List&lt;PortfolioEntityId&gt;**](PortfolioEntityId.md) | The transaction portfolios to build transactions for. Each must be a single transaction portfolio, not a portfolio group. Repeated identifiers are built once. | [default to List<PortfolioEntityId>]
**queryParameters** | [**TransactionQueryParameters**](TransactionQueryParameters.md) |  | [default to TransactionQueryParameters]

```java
import com.finbourne.sdk.services.lusid.model.BuildTransactionsForPortfoliosRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<PortfolioEntityId> portfolioIds = new List<PortfolioEntityId>();
TransactionQueryParameters queryParameters = new TransactionQueryParameters();


BuildTransactionsForPortfoliosRequest buildTransactionsForPortfoliosRequestInstance = new BuildTransactionsForPortfoliosRequest()
    .portfolioIds(portfolioIds)
    .queryParameters(queryParameters);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)