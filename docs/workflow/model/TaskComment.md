# com.finbourne.sdk.services.workflow.model.TaskComment
classname TaskComment
A Comment on a Task. Adding a Comment does not change the state of the Task it is on

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**UUID**](UUID.md) | The unique identifier of the Comment | [default to UUID]
**taskId** | [**UUID**](UUID.md) | The Id of the Task the Comment is on | [default to UUID]
**text** | **String** | The text of the Comment | [default to String]
**version** | [**VersionInfo**](VersionInfo.md) |  | [optional] [default to VersionInfo]

```java
import com.finbourne.sdk.services.workflow.model.TaskComment;
import java.util.*;
import java.lang.System;
import java.net.URI;

UUID id = "example id";
UUID taskId = "example taskId";
String text = "example text";
VersionInfo version = new VersionInfo();


TaskComment taskCommentInstance = new TaskComment()
    .id(id)
    .taskId(taskId)
    .text(text)
    .version(version);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)