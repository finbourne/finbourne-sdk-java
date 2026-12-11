# com.finbourne.sdk.services.lusid.model.ComplianceV3ResolvedPortfolioRulesResponse
classname ComplianceV3ResolvedPortfolioRulesResponse
The V3 compliance rules that apply to a portfolio, each with its definition and how it came to apply.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**rules** | [**List&lt;ComplianceV3ResolvedPortfolioRule&gt;**](ComplianceV3ResolvedPortfolioRule.md) |  | [optional] [default to List<ComplianceV3ResolvedPortfolioRule>]

```java
import com.finbourne.sdk.services.lusid.model.ComplianceV3ResolvedPortfolioRulesResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId portfolioId = new ResourceId();
OffsetDateTime asAt = OffsetDateTime.now();
@javax.annotation.Nullable List<ComplianceV3ResolvedPortfolioRule> rules = new List<ComplianceV3ResolvedPortfolioRule>();


ComplianceV3ResolvedPortfolioRulesResponse complianceV3ResolvedPortfolioRulesResponseInstance = new ComplianceV3ResolvedPortfolioRulesResponse()
    .portfolioId(portfolioId)
    .asAt(asAt)
    .rules(rules);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)