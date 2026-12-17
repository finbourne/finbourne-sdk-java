# com.finbourne.sdk.services.insights.model.RequestsPerMinuteBucket
classname RequestsPerMinuteBucket
One minute of request activity for a single service and endpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**minuteBucket** | [**OffsetDateTime**](OffsetDateTime.md) | Start of the whole minute this row covers, in UTC. | [default to OffsetDateTime]
**service** | **String** | The name of the service (application) that handled the requests. | [optional] [default to String]
**endpoint** | **String** | The endpoint (API operation) the requests were made to. | [optional] [default to String]
**totalRequests** | **Long** | The number of requests in this minute, or null if not reported. | [optional] [default to Long]
**requests2xx** | **Long** | The number of requests in this minute that returned a 2xx status code, or null if not reported. | [optional] [default to Long]
**requests3xx** | **Long** | The number of requests in this minute that returned a 3xx status code, or null if not reported. | [optional] [default to Long]
**requests4xx** | **Long** | The number of requests in this minute that returned a 4xx status code, or null if not reported. | [optional] [default to Long]
**requests5xx** | **Long** | The number of requests in this minute that returned a 5xx status code, or null if not reported. | [optional] [default to Long]
**requests400** | **Long** | The number of requests in this minute that returned 400 Bad Request, or null if not reported. | [optional] [default to Long]
**requests401** | **Long** | The number of requests in this minute that returned 401 Unauthorized, or null if not reported. | [optional] [default to Long]
**requests403** | **Long** | The number of requests in this minute that returned 403 Forbidden, or null if not reported. | [optional] [default to Long]
**requests429** | **Long** | The number of requests in this minute that returned 429 Too Many Requests, or null if not reported. | [optional] [default to Long]
**durationSumMs** | **java.math.BigDecimal** | The sum of the request durations in this minute, in milliseconds, or null if not reported. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.insights.model.RequestsPerMinuteBucket;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime minuteBucket = OffsetDateTime.now();
@javax.annotation.Nullable String service = "example service";
@javax.annotation.Nullable String endpoint = "example endpoint";
@javax.annotation.Nullable Long totalRequests = new Long("100.00");
@javax.annotation.Nullable Long requests2xx = new Long("100.00");
@javax.annotation.Nullable Long requests3xx = new Long("100.00");
@javax.annotation.Nullable Long requests4xx = new Long("100.00");
@javax.annotation.Nullable Long requests5xx = new Long("100.00");
@javax.annotation.Nullable Long requests400 = new Long("100.00");
@javax.annotation.Nullable Long requests401 = new Long("100.00");
@javax.annotation.Nullable Long requests403 = new Long("100.00");
@javax.annotation.Nullable Long requests429 = new Long("100.00");
@javax.annotation.Nullable java.math.BigDecimal durationSumMs = new java.math.BigDecimal("100.00");


RequestsPerMinuteBucket requestsPerMinuteBucketInstance = new RequestsPerMinuteBucket()
    .minuteBucket(minuteBucket)
    .service(service)
    .endpoint(endpoint)
    .totalRequests(totalRequests)
    .requests2xx(requests2xx)
    .requests3xx(requests3xx)
    .requests4xx(requests4xx)
    .requests5xx(requests5xx)
    .requests400(requests400)
    .requests401(requests401)
    .requests403(requests403)
    .requests429(requests429)
    .durationSumMs(durationSumMs);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)