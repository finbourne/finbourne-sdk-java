# com.finbourne.sdk.services.lusid.model.ClosedPeriodVersion
classname ClosedPeriodVersion

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**versionAsAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt at which this version was published. Querying with this asAt reads the Timeline as this version left it. | [optional] [default to OffsetDateTime]
**causes** | **List&lt;String&gt;** | Why this version was written. The available values are: Created, Reclosed, CloseAsAtsRaised, PredecessorReclosed, RecloseReverted, PredecessorReverted, PostCloseActivitiesChanged, Renamed, Confirmed, Unconfirmed, StatusChanged, PropertiesChanged, CloseAsAtsChanged, DeemedDisposalsChanged. All but Renamed, Confirmed, Unconfirmed, StatusChanged and PropertiesChanged change what the Closed Period contains. CloseAsAtsChanged is a change of cut-offs whose cause is not known. | [optional] [default to List<String>]
**cutOffs** | [**ClosedPeriodCutOffs**](ClosedPeriodCutOffs.md) |  | [optional] [default to ClosedPeriodCutOffs]
**status** | **String** | The status of the Closed Period. | [optional] [default to String]
**branchStatus** | **String** | The branch status of the closed period, e.g. Confirmed/Unconfirmed. | [optional] [default to String]
**displayName** | **String** | The name of the Closed Period. | [optional] [default to String]
**rootClosedPeriodId** | **String** | For a version written by a re-close, the Id of the Closed Period that was re-closed. | [optional] [default to String]
**reason** | **String** | For a version written by a re-close, the reason given for it. | [optional] [default to String]
**userId** | **String** | The Id of the user who made the change. | [optional] [default to String]
**requestId** | **String** | The Id of the request that made the change. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.ClosedPeriodVersion;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime versionAsAt = OffsetDateTime.now();
@javax.annotation.Nullable List<String> causes = new List<String>();
ClosedPeriodCutOffs cutOffs = new ClosedPeriodCutOffs();
@javax.annotation.Nullable String status = "example status";
@javax.annotation.Nullable String branchStatus = "example branchStatus";
@javax.annotation.Nullable String displayName = "example displayName";
@javax.annotation.Nullable String rootClosedPeriodId = "example rootClosedPeriodId";
@javax.annotation.Nullable String reason = "example reason";
@javax.annotation.Nullable String userId = "example userId";
@javax.annotation.Nullable String requestId = "example requestId";


ClosedPeriodVersion closedPeriodVersionInstance = new ClosedPeriodVersion()
    .versionAsAt(versionAsAt)
    .causes(causes)
    .cutOffs(cutOffs)
    .status(status)
    .branchStatus(branchStatus)
    .displayName(displayName)
    .rootClosedPeriodId(rootClosedPeriodId)
    .reason(reason)
    .userId(userId)
    .requestId(requestId);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)