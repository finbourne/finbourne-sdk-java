# com.finbourne.sdk.services.lusid.model.RecReviewPreviousInstances
classname RecReviewPreviousInstances
Whether a run takes over the review of open exceptions that earlier, locked instances left behind.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**adoptAndReviewOpenExceptions** | **Boolean** | Whether each run adopts the open exceptions that earlier, locked instances left behind. An adopted result stays a result of its own instance. The adopting run sets its review status to Required, and the result set of the same rec type counts it in its adopted counts and its review counts. | [default to Boolean]
**recTypes** | **List&lt;String&gt;** | The rec types whose runs adopt. Each must be a rec type the definition reconciles. Null or empty means every rec type of the definition. | [optional] [default to List<String>]

```java
import com.finbourne.sdk.services.lusid.model.RecReviewPreviousInstances;
import java.util.*;
import java.lang.System;
import java.net.URI;

Boolean adoptAndReviewOpenExceptions = true;
@javax.annotation.Nullable List<String> recTypes = new List<String>();


RecReviewPreviousInstances recReviewPreviousInstancesInstance = new RecReviewPreviousInstances()
    .adoptAndReviewOpenExceptions(adoptAndReviewOpenExceptions)
    .recTypes(recTypes);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)