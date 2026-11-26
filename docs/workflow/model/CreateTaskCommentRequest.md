# com.finbourne.sdk.services.workflow.model.CreateTaskCommentRequest
classname CreateTaskCommentRequest
Contains information for adding a Comment to a Task

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**text** | **String** | The text of the Comment | [default to String]

```java
import com.finbourne.sdk.services.workflow.model.CreateTaskCommentRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String text = "example text";


CreateTaskCommentRequest createTaskCommentRequestInstance = new CreateTaskCommentRequest()
    .text(text);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)