# com.finbourne.sdk.services.lusid.model.MissingMovementOption
classname MissingMovementOption
A movement option one of a transaction type's line legs must carry for the register to see what it books, and does not, named by that movement.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**movementName** | **String** | The name of the movement that carries the delta. | [optional] [default to String]
**side** | **String** | The side of the movement that carries the delta. | [default to String]
**option** | **String** | The movement option the leg lacks. Currently always &#39;Registry&#39;. | [default to String]

```java
import com.finbourne.sdk.services.lusid.model.MissingMovementOption;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String movementName = "example movementName";
String side = "example side";
String option = "example option";


MissingMovementOption missingMovementOptionInstance = new MissingMovementOption()
    .movementName(movementName)
    .side(side)
    .option(option);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)