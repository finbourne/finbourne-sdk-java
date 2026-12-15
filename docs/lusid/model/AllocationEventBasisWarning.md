# com.finbourne.sdk.services.lusid.model.AllocationEventBasisWarning
classname AllocationEventBasisWarning
One thing the basis source had to work around when it read the register for an Allocation Event.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **String** | The warning, for example MissingFeeRate or RoundingPartnerNotParticipant. | [optional] [default to String]
**investorRecordId** | **String** | The investor record the warning concerns, or absent when it concerns the event as a whole. | [optional] [default to String]
**commitmentLineId** | **String** | The commitment (register) line the warning concerns, for example the line a DealPaidInLineWeighsNothing warning found with nothing paid into the deal. Absent when the warning concerns the investor record or the event as a whole. | [optional] [default to String]
**originMemberShortCode** | **String** | The deal the warning concerns, as the short code of the structure member it originates from, for example the deal a DealPaidInLineWeighsNothing warning&#39;s line has paid nothing into. Absent when the warning concerns no one deal. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.AllocationEventBasisWarning;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String code = "example code";
@javax.annotation.Nullable String investorRecordId = "example investorRecordId";
@javax.annotation.Nullable String commitmentLineId = "example commitmentLineId";
@javax.annotation.Nullable String originMemberShortCode = "example originMemberShortCode";


AllocationEventBasisWarning allocationEventBasisWarningInstance = new AllocationEventBasisWarning()
    .code(code)
    .investorRecordId(investorRecordId)
    .commitmentLineId(commitmentLineId)
    .originMemberShortCode(originMemberShortCode);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)