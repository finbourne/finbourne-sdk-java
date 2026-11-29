# com.finbourne.sdk.services.lusid.model.IndicativeAmountMetric
classname IndicativeAmountMetric
The amount a seed amount grows to: the seed amount multiplied by one plus the return over the metric's  window. Without a window that is the return of each period, as for the lookback 'PERIODRETURN', so every  period starts again from the seed amount.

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