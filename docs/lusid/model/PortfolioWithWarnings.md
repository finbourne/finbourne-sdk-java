# com.finbourne.sdk.services.lusid.model.PortfolioWithWarnings
classname PortfolioWithWarnings
A portfolio together with warnings about its configuration.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolio** | [**Portfolio**](Portfolio.md) |  | [optional] [default to Portfolio]
**warnings** | [**List&lt;Warning&gt;**](Warning.md) |  | [optional] [default to List<Warning>]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.sdk.services.lusid.model.PortfolioWithWarnings;
import java.util.*;
import java.lang.System;
import java.net.URI;

Portfolio portfolio = new Portfolio();
@javax.annotation.Nullable List<Warning> warnings = new List<Warning>();
@javax.annotation.Nullable List<Link> links = new List<Link>();


PortfolioWithWarnings portfolioWithWarningsInstance = new PortfolioWithWarnings()
    .portfolio(portfolio)
    .warnings(warnings)
    .links(links);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)