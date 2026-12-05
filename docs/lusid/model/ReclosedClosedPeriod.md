# com.finbourne.sdk.services.lusid.model.ReclosedClosedPeriod
classname ReclosedClosedPeriod

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**closedPeriodId** | **String** | The unique Id of the Closed Period. The ClosedPeriodId, together with the Timeline Scope and Code, uniquely identifies a Closed Period | [optional] [default to String]
**cause** | **String** | Why the Closed Period is versioned. The available values are: Reclosed, CloseAsAtsRaised, PredecessorReclosed. | [optional] [default to String]
**before** | [**ClosedPeriodCutOffs**](ClosedPeriodCutOffs.md) |  | [optional] [default to ClosedPeriodCutOffs]
**after** | [**ClosedPeriodCutOffs**](ClosedPeriodCutOffs.md) |  | [optional] [default to ClosedPeriodCutOffs]

```java
import com.finbourne.sdk.services.lusid.model.ReclosedClosedPeriod;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String closedPeriodId = "example closedPeriodId";
@javax.annotation.Nullable String cause = "example cause";
ClosedPeriodCutOffs before = new ClosedPeriodCutOffs();
ClosedPeriodCutOffs after = new ClosedPeriodCutOffs();


ReclosedClosedPeriod reclosedClosedPeriodInstance = new ReclosedClosedPeriod()
    .closedPeriodId(closedPeriodId)
    .cause(cause)
    .before(before)
    .after(after);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)