# com.finbourne.sdk.services.lusid.model.QueryWithholdingTaxClaimCorrectionsRequest
classname QueryWithholdingTaxClaimCorrectionsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**claimId** | **String** | The id of the claim: the id of the instrument event that booked its dividends, or the id of the dividend transaction when the dividend is not from an event. | [default to String]
**effectiveAt** | **String** | The effective datetime or cut label at which to read the claim. The corrections are those of the instructions that are dated up to this datetime. Defaults to the current LUSID system datetime if not specified. | [optional] [default to String]
**includeYearEnd** | **Boolean** | Whether each correction says if it is since the last year-end of the portfolio&#39;s fund, and whether a booking that is late for that year-end is listed. It reads the year-end of the fund, so set it only when the answer is used. Defaults to false. | [optional] [default to Boolean]

```java
import com.finbourne.sdk.services.lusid.model.QueryWithholdingTaxClaimCorrectionsRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId portfolioId = new ResourceId();
String claimId = "example claimId";
@javax.annotation.Nullable String effectiveAt = "example effectiveAt";
Boolean includeYearEnd = true;


QueryWithholdingTaxClaimCorrectionsRequest queryWithholdingTaxClaimCorrectionsRequestInstance = new QueryWithholdingTaxClaimCorrectionsRequest()
    .portfolioId(portfolioId)
    .claimId(claimId)
    .effectiveAt(effectiveAt)
    .includeYearEnd(includeYearEnd);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)