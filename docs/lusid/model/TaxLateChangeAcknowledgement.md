# com.finbourne.sdk.services.lusid.model.TaxLateChangeAcknowledgement
classname TaxLateChangeAcknowledgement

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**impactDigest** | **String** | The digest of the late changes that were acknowledged. | [default to String]
**acknowledgedAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt the late changes were acknowledged at. | [default to OffsetDateTime]
**userId** | **String** | The user who acknowledged the late changes. | [default to String]
**reason** | **String** | The reason given for the acknowledgement. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.TaxLateChangeAcknowledgement;
import java.util.*;
import java.lang.System;
import java.net.URI;

String impactDigest = "example impactDigest";
OffsetDateTime acknowledgedAt = OffsetDateTime.now();
String userId = "example userId";
@javax.annotation.Nullable String reason = "example reason";


TaxLateChangeAcknowledgement taxLateChangeAcknowledgementInstance = new TaxLateChangeAcknowledgement()
    .impactDigest(impactDigest)
    .acknowledgedAt(acknowledgedAt)
    .userId(userId)
    .reason(reason);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)