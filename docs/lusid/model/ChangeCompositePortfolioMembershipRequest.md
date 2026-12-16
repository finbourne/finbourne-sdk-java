# com.finbourne.sdk.services.lusid.model.ChangeCompositePortfolioMembershipRequest
classname ChangeCompositePortfolioMembershipRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**fromDate** | [**OffsetDateTime**](OffsetDateTime.md) | The effective date from which the constituent is a member of the composite portfolio. Defaults to the constituent&#39;s creation date. A date later than the constituent&#39;s creation date is accepted only when the constituent has every sub-holding key of the composite portfolio. The date must not be earlier than the end of an earlier membership of the same constituent. Must not be supplied together with ToDate. | [optional] [default to OffsetDateTime]
**toDate** | [**OffsetDateTime**](OffsetDateTime.md) | The effective date at which the constituent&#39;s open membership of the composite portfolio ends. When supplied, FromDate must not be supplied. The constituent is a member up to but not including this date, which must be later than the date the membership starts and later than the creation date of the composite portfolio. An end is accepted only when the constituent has every sub-holding key of the composite portfolio. When not supplied, the constituent is added. | [optional] [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.lusid.model.ChangeCompositePortfolioMembershipRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId portfolioId = new ResourceId();
@javax.annotation.Nullable OffsetDateTime fromDate = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime toDate = OffsetDateTime.now();


ChangeCompositePortfolioMembershipRequest changeCompositePortfolioMembershipRequestInstance = new ChangeCompositePortfolioMembershipRequest()
    .portfolioId(portfolioId)
    .fromDate(fromDate)
    .toDate(toDate);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)