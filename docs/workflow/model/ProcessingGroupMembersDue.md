# com.finbourne.sdk.services.workflow.model.ProcessingGroupMembersDue
classname ProcessingGroupMembersDue
Configuration for a Worker that finds the funds and NAV types a LUSID processing group is due to process

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **String** | The type of worker | [default to String]

```java
import com.finbourne.sdk.services.workflow.model.ProcessingGroupMembersDue;
import java.util.*;
import java.lang.System;
import java.net.URI;

String type = "example type";


ProcessingGroupMembersDue processingGroupMembersDueInstance = new ProcessingGroupMembersDue()
    .type(type);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)