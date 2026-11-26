# com.finbourne.sdk.services.lusid.model.ReturnMetric
classname ReturnMetric
The rate of return over each period of the grid, or over a window looking back from each period when  one is given.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**window** | [**ReturnsMetricWindow**](ReturnsMetricWindow.md) |  | [optional] [default to ReturnsMetricWindow]
**type** | **String** | Available values: Return, IndicativeAmount, Volatility. | [default to String]
**alias** | **String** |  | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.ReturnMetric;
import java.util.*;
import java.lang.System;
import java.net.URI;

ReturnsMetricWindow window = new ReturnsMetricWindow();
String type = "example type";
@javax.annotation.Nullable String alias = "example alias";


ReturnMetric returnMetricInstance = new ReturnMetric()
    .window(window)
    .type(type)
    .alias(alias);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)