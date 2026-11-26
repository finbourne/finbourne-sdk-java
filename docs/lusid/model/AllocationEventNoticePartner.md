# com.finbourne.sdk.services.lusid.model.AllocationEventNoticePartner
classname AllocationEventNoticePartner
The partner a notice is addressed to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**investorRecordId** | **String** | The investor record identifier of the partner. | [default to String]
**displayName** | **String** | The display name of the partner. | [optional] [default to String]
**commitment** | **java.math.BigDecimal** | The partner&#39;s committed capital on the fund the event allocates over at the event date, summed over the lines the event allocates to there; for a partner looked through to, its line on the feeder. Never the partner&#39;s total across funds. | [default to java.math.BigDecimal]
**lines** | [**List&lt;AllocationEventNoticePartnerLine&gt;**](AllocationEventNoticePartnerLine.md) | The register lines the partner was allocated on, one per line, each with the fund whose register holds it, its commitment at the event date and the partner&#39;s share landing on it. The shares sum to the net amount due before tax withheld. | [optional] [default to List<AllocationEventNoticePartnerLine>]

```java
import com.finbourne.sdk.services.lusid.model.AllocationEventNoticePartner;
import java.util.*;
import java.lang.System;
import java.net.URI;

String investorRecordId = "example investorRecordId";
@javax.annotation.Nullable String displayName = "example displayName";
java.math.BigDecimal commitment = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable List<AllocationEventNoticePartnerLine> lines = new List<AllocationEventNoticePartnerLine>();


AllocationEventNoticePartner allocationEventNoticePartnerInstance = new AllocationEventNoticePartner()
    .investorRecordId(investorRecordId)
    .displayName(displayName)
    .commitment(commitment)
    .lines(lines);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)