# com.finbourne.sdk.services.lusid.model.PackRegisterDelta
classname PackRegisterDelta
A register balance delta: a partners' capital balance, the direction it moves in once booked and the figure it moves by.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **String** | The holding property key of the register balance, for example PaidInCapital or UncalledCommitment. | [default to String]
**direction** | **String** | The direction the balance moves in when the type is booked, the movement&#39;s own direction folded into the delta&#39;s. Available values: Increase, Decrease. | [default to String]
**source** | **String** | The movement figure the delta moves the balance by. Available values: Amount, Units, PortfolioAmount, ProportionOfBalance, PortfolioAmountAtAverageRate. | [default to String]

```java
import com.finbourne.sdk.services.lusid.model.PackRegisterDelta;
import java.util.*;
import java.lang.System;
import java.net.URI;

String key = "example key";
String direction = "example direction";
String source = "example source";


PackRegisterDelta packRegisterDeltaInstance = new PackRegisterDelta()
    .key(key)
    .direction(direction)
    .source(source);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)