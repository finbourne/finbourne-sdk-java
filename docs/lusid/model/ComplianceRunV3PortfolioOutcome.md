# com.finbourne.sdk.services.lusid.model.ComplianceRunV3PortfolioOutcome
classname ComplianceRunV3PortfolioOutcome
The outcome of a saved compliance run's result for one portfolio.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**outcome** | **String** | Available values: Success, Warning, Failure, MissingData, Errored. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.ComplianceRunV3PortfolioOutcome;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId portfolioId = new ResourceId();
@javax.annotation.Nullable String outcome = "example outcome";


ComplianceRunV3PortfolioOutcome complianceRunV3PortfolioOutcomeInstance = new ComplianceRunV3PortfolioOutcome()
    .portfolioId(portfolioId)
    .outcome(outcome);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)