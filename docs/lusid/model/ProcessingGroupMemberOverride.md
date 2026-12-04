# com.finbourne.sdk.services.lusid.model.ProcessingGroupMemberOverride
classname ProcessingGroupMemberOverride
A member override of a Processing Group: for one fund and NAV type, an extra NAV point (Add) or a NAV point the  member is left out of (Remove), at a local date and optional time in the group's time zone.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fundScope** | **String** | The scope of the fund. | [default to String]
**fundCode** | **String** | The code of the fund. | [default to String]
**navTypeCode** | **String** | The code of the fund&#39;s NAV type, e.g. Official. Together with the fund it is the member. | [default to String]
**_localDate** | **String** | The local date (yyyy-MM-dd) in the group&#39;s time zone. | [default to String]
**_localTime** | **String** | The local time (HH:mm) in the group&#39;s time zone. Required for an Add on a group with times of day. Without it a  Remove leaves the member out at every NAV point on the local date; a group without times of day takes no time. | [optional] [default to String]
**action** | **String** | Add (the member gets an extra NAV point, at which only the members added there are due) or Remove (the member  is left out; the point must be scheduled). Available values: Add, Remove. | [default to String]
**navProductionStage** | **String** | The NAV production stage an Add&#39;s NAV point produces: Estimate, Candidate or Final. Defaults to Estimate. Only an  Add takes one. Available values: Estimate, Candidate, Final. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.ProcessingGroupMemberOverride;
import java.util.*;
import java.lang.System;
import java.net.URI;

String fundScope = "example fundScope";
String fundCode = "example fundCode";
String navTypeCode = "example navTypeCode";
String localDate = "example localDate";
@javax.annotation.Nullable String localTime = "example localTime";
String action = "example action";
@javax.annotation.Nullable String navProductionStage = "example navProductionStage";


ProcessingGroupMemberOverride processingGroupMemberOverrideInstance = new ProcessingGroupMemberOverride()
    .fundScope(fundScope)
    .fundCode(fundCode)
    .navTypeCode(navTypeCode)
    .localDate(localDate)
    .localTime(localTime)
    .action(action)
    .navProductionStage(navProductionStage);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)