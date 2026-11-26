# com.finbourne.sdk.services.lusid.model.ReturnsMetricWindow
classname ReturnsMetricWindow
The window a metric looks back over from each period of the grid, such as the last three months or the  time since inception, and how the metric is reported over it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**lookback** | **String** |  | [default to String]
**allowPartial** | **Boolean** |  | [optional] [default to Boolean]
**annualised** | **Boolean** |  | [optional] [default to Boolean]

```java
import com.finbourne.sdk.services.lusid.model.ReturnsMetricWindow;
import java.util.*;
import java.lang.System;
import java.net.URI;

String lookback = "example lookback";
Boolean allowPartial = true;
Boolean annualised = true;


ReturnsMetricWindow returnsMetricWindowInstance = new ReturnsMetricWindow()
    .lookback(lookback)
    .allowPartial(allowPartial)
    .annualised(annualised);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)