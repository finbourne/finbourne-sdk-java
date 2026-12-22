# com.finbourne.sdk.services.lusid.model.RecResultStreakMember
classname RecResultStreakMember
A member of a result's streak, tagged relative to the requested result.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**result** | [**RecResult**](RecResult.md) |  | [default to RecResult]
**streakTypes** | **List&lt;String&gt;** | Which streaks the member shares with the requested result: always Core; Difference when, on every link between them, the difference of each aggregate rule is unchanged and each non-numeric rule with a difference above zero has the same two values; Open when it, the requested result and every member between them have an open exception. The requested result is always Difference. Available values: Core, Difference, Open. | [default to List<String>]
**relation** | **String** | Where the member sits relative to the requested result: Predecessor in an earlier instance, Requested for the result itself, Successor in a later instance. Available values: Predecessor, Requested, Successor. | [default to String]

```java
import com.finbourne.sdk.services.lusid.model.RecResultStreakMember;
import java.util.*;
import java.lang.System;
import java.net.URI;

RecResult result = new RecResult();
List<String> streakTypes = new List<String>();
String relation = "example relation";


RecResultStreakMember recResultStreakMemberInstance = new RecResultStreakMember()
    .result(result)
    .streakTypes(streakTypes)
    .relation(relation);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)