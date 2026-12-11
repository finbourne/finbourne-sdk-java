# com.finbourne.sdk.services.lusid.model.ComplianceV3ResolvedPortfolioRule
classname ComplianceV3ResolvedPortfolioRule
A V3 compliance rule that applies to a portfolio, and how it came to apply.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rule** | [**ComplianceRuleV3Response**](ComplianceRuleV3Response.md) |  | [optional] [default to ComplianceRuleV3Response]
**source** | **String** | Available values: Direct. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.ComplianceV3ResolvedPortfolioRule;
import java.util.*;
import java.lang.System;
import java.net.URI;

ComplianceRuleV3Response rule = new ComplianceRuleV3Response();
@javax.annotation.Nullable String source = "example source";


ComplianceV3ResolvedPortfolioRule complianceV3ResolvedPortfolioRuleInstance = new ComplianceV3ResolvedPortfolioRule()
    .rule(rule)
    .source(source);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)