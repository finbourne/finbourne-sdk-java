# com.finbourne.sdk.services.lusid.model.CompositePortfolioConstituentRequest
classname CompositePortfolioConstituentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**fromDate** | [**OffsetDateTime**](OffsetDateTime.md) | The effective date from which the constituent is a member of the composite portfolio. Defaults to the constituent&#39;s creation date. A date later than the constituent&#39;s creation date is accepted only when the constituent has every sub-holding key of the composite portfolio. | [optional] [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.lusid.model.CompositePortfolioConstituentRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId portfolioId = new ResourceId();
@javax.annotation.Nullable OffsetDateTime fromDate = OffsetDateTime.now();


CompositePortfolioConstituentRequest compositePortfolioConstituentRequestInstance = new CompositePortfolioConstituentRequest()
    .portfolioId(portfolioId)
    .fromDate(fromDate);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)