# com.finbourne.sdk.services.lusid.model.ChangeCompositePortfolioMembershipRequest
classname ChangeCompositePortfolioMembershipRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**fromDate** | [**OffsetDateTime**](OffsetDateTime.md) | The effective date from which the constituent contributes to the composite portfolio. Defaults to the constituent&#39;s creation date, and must not be later than it, because a constituent contributes its whole history. | [optional] [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.lusid.model.ChangeCompositePortfolioMembershipRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId portfolioId = new ResourceId();
@javax.annotation.Nullable OffsetDateTime fromDate = OffsetDateTime.now();


ChangeCompositePortfolioMembershipRequest changeCompositePortfolioMembershipRequestInstance = new ChangeCompositePortfolioMembershipRequest()
    .portfolioId(portfolioId)
    .fromDate(fromDate);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)