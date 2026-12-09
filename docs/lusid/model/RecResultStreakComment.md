# com.finbourne.sdk.services.lusid.model.RecResultStreakComment
classname RecResultStreakComment
The latest comment on an earlier member of a streak, with the member it was written on.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**result** | [**RecAgedResult**](RecAgedResult.md) |  | [default to RecAgedResult]
**streakTypes** | **List&lt;String&gt;** | That member&#39;s streaks relative to this result: always Core, Difference if every link from that member to this result is Difference, and Open if that member is in the open sub-streak. Available values: Core, Difference, Open. | [default to List<String>]
**comment** | [**RecUserComment**](RecUserComment.md) |  | [default to RecUserComment]

```java
import com.finbourne.sdk.services.lusid.model.RecResultStreakComment;
import java.util.*;
import java.lang.System;
import java.net.URI;

RecAgedResult result = new RecAgedResult();
List<String> streakTypes = new List<String>();
RecUserComment comment = new RecUserComment();


RecResultStreakComment recResultStreakCommentInstance = new RecResultStreakComment()
    .result(result)
    .streakTypes(streakTypes)
    .comment(comment);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)