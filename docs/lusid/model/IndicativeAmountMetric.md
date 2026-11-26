# com.finbourne.sdk.services.lusid.model.IndicativeAmountMetric
classname IndicativeAmountMetric
The amount a seed amount has grown to by the end of each period of the grid: the seed amount multiplied by  one plus the return since the start of the requested range, geometrically linking the period returns, or  by one plus the return over a window looking back from each period when one is given.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**seedAmount** | **String** |  | [default to String]
**window** | [**ReturnsMetricWindow**](ReturnsMetricWindow.md) |  | [optional] [default to ReturnsMetricWindow]
**type** | **String** | Available values: Return, IndicativeAmount, Volatility. | [default to String]
**alias** | **String** |  | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.IndicativeAmountMetric;
import java.util.*;
import java.lang.System;
import java.net.URI;

String seedAmount = "example seedAmount";
ReturnsMetricWindow window = new ReturnsMetricWindow();
String type = "example type";
@javax.annotation.Nullable String alias = "example alias";


IndicativeAmountMetric indicativeAmountMetricInstance = new IndicativeAmountMetric()
    .seedAmount(seedAmount)
    .window(window)
    .type(type)
    .alias(alias);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)