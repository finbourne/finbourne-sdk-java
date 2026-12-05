# com.finbourne.sdk.services.lusid.model.ProcessingGroupWorkflowLinkStatus
classname ProcessingGroupWorkflowLinkStatus
How the launcher on a Processing Group's workflow compares with the Processing Group.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **String** | The state of the launcher that starts the Processing Group&#39;s workflow: NotLinked, WorkflowMissing, LauncherMissing, LauncherOutOfStep or InStep. | [optional] [default to String]
**message** | **String** | A short description of the state. | [optional] [default to String]
**differences** | **List&lt;String&gt;** | The parts of the launcher that differ from the Processing Group when it is out of step, such as its times, time zone or run-as user. | [optional] [default to List<String>]

```java
import com.finbourne.sdk.services.lusid.model.ProcessingGroupWorkflowLinkStatus;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String state = "example state";
@javax.annotation.Nullable String message = "example message";
@javax.annotation.Nullable List<String> differences = new List<String>();


ProcessingGroupWorkflowLinkStatus processingGroupWorkflowLinkStatusInstance = new ProcessingGroupWorkflowLinkStatus()
    .state(state)
    .message(message)
    .differences(differences);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)