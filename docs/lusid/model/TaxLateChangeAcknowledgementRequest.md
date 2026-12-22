# com.finbourne.sdk.services.lusid.model.TaxLateChangeAcknowledgementRequest
classname TaxLateChangeAcknowledgementRequest
A request to acknowledge the late changes to a tax period: the period, the digest of the impact that was read and  the reason the changes are accepted.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**taxPeriod** | **String** | The tax period whose late changes are acknowledged: a calendar year as four digits. | [default to String]
**impactDigest** | **String** | The impactDigest of the impact that was read with GetTaxLateChangeImpact. The request is refused when it is not the digest of the late changes as they stand now. | [default to String]
**reason** | **String** | The reason the late changes are accepted. It is kept on the acknowledgement. | [default to String]

```java
import com.finbourne.sdk.services.lusid.model.TaxLateChangeAcknowledgementRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String taxPeriod = "example taxPeriod";
String impactDigest = "example impactDigest";
String reason = "example reason";


TaxLateChangeAcknowledgementRequest taxLateChangeAcknowledgementRequestInstance = new TaxLateChangeAcknowledgementRequest()
    .taxPeriod(taxPeriod)
    .impactDigest(impactDigest)
    .reason(reason);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)