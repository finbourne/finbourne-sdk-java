# com.finbourne.sdk.services.insights.model.ServiceRequests
classname ServiceRequests
The request volume, counts by status and server-error rate for a single service over the window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service** | **String** | The name of the service (application) that handled the requests. | [optional] [default to String]
**totalRequests** | **Long** | The number of requests over the window, or null if not reported. | [optional] [default to Long]
**requests2xx** | **Long** | The number of requests over the window that returned a 2xx status code, or null if not reported. | [optional] [default to Long]
**requests3xx** | **Long** | The number of requests over the window that returned a 3xx status code, or null if not reported. | [optional] [default to Long]
**requests4xx** | **Long** | The number of requests over the window that returned a 4xx status code, or null if not reported. | [optional] [default to Long]
**requests5xx** | **Long** | The number of requests over the window that returned a 5xx status code, or null if not reported. | [optional] [default to Long]
**requests400** | **Long** | The number of requests over the window that returned 400 Bad Request, or null if not reported. | [optional] [default to Long]
**requests401** | **Long** | The number of requests over the window that returned 401 Unauthorized, or null if not reported. | [optional] [default to Long]
**requests403** | **Long** | The number of requests over the window that returned 403 Forbidden, or null if not reported. | [optional] [default to Long]
**requests429** | **Long** | The number of requests over the window that returned 429 Too Many Requests, or null if not reported. | [optional] [default to Long]
**pct5xx** | **java.math.BigDecimal** | The percentage of requests that returned a 5xx status code, or null if not reported. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.insights.model.ServiceRequests;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String service = "example service";
@javax.annotation.Nullable Long totalRequests = new Long("100.00");
@javax.annotation.Nullable Long requests2xx = new Long("100.00");
@javax.annotation.Nullable Long requests3xx = new Long("100.00");
@javax.annotation.Nullable Long requests4xx = new Long("100.00");
@javax.annotation.Nullable Long requests5xx = new Long("100.00");
@javax.annotation.Nullable Long requests400 = new Long("100.00");
@javax.annotation.Nullable Long requests401 = new Long("100.00");
@javax.annotation.Nullable Long requests403 = new Long("100.00");
@javax.annotation.Nullable Long requests429 = new Long("100.00");
@javax.annotation.Nullable java.math.BigDecimal pct5xx = new java.math.BigDecimal("100.00");


ServiceRequests serviceRequestsInstance = new ServiceRequests()
    .service(service)
    .totalRequests(totalRequests)
    .requests2xx(requests2xx)
    .requests3xx(requests3xx)
    .requests4xx(requests4xx)
    .requests5xx(requests5xx)
    .requests400(requests400)
    .requests401(requests401)
    .requests403(requests403)
    .requests429(requests429)
    .pct5xx(pct5xx);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)