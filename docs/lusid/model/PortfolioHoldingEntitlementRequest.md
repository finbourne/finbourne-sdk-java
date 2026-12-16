# com.finbourne.sdk.services.lusid.model.PortfolioHoldingEntitlementRequest
classname PortfolioHoldingEntitlementRequest
A holding entitlement to create or update, with the portfolio it belongs to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**holdingEntitlement** | [**HoldingEntitlementRequest**](HoldingEntitlementRequest.md) |  | [default to HoldingEntitlementRequest]

```java
import com.finbourne.sdk.services.lusid.model.PortfolioHoldingEntitlementRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId portfolioId = new ResourceId();
HoldingEntitlementRequest holdingEntitlement = new HoldingEntitlementRequest();


PortfolioHoldingEntitlementRequest portfolioHoldingEntitlementRequestInstance = new PortfolioHoldingEntitlementRequest()
    .portfolioId(portfolioId)
    .holdingEntitlement(holdingEntitlement);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)