# com.finbourne.sdk.services.lusid.model.DeleteWithholdingTaxClaimDeadlineRequest
classname DeleteWithholdingTaxClaimDeadlineRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fund** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**taxMarket** | **String** | The tax market the deadline applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. | [default to String]
**effectiveAt** | **String** | The effective datetime or cut label of the deadline. The deadline applies to a claim whose pay date is on or after the UTC date of this datetime. With the fund and the tax market it identifies the deadline: a later effectiveAt for the same fund and tax market supersedes it from that date. | [default to String]

```java
import com.finbourne.sdk.services.lusid.model.DeleteWithholdingTaxClaimDeadlineRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId fund = new ResourceId();
String taxMarket = "example taxMarket";
String effectiveAt = "example effectiveAt";


DeleteWithholdingTaxClaimDeadlineRequest deleteWithholdingTaxClaimDeadlineRequestInstance = new DeleteWithholdingTaxClaimDeadlineRequest()
    .fund(fund)
    .taxMarket(taxMarket)
    .effectiveAt(effectiveAt);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)