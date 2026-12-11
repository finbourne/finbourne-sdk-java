# CandelaTracesApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getTraceDiagram**](CandelaTracesApi.md#getTraceDiagram) | **GET** /insights/api/candelatraces/{traceId}/diagram | [EARLY ACCESS] GetTraceDiagram: Get the diagram representation for a specific trace. |
| [**getTraceLog**](CandelaTracesApi.md#getTraceLog) | **GET** /insights/api/candelatraces/{traceId} | [EARLY ACCESS] GetTraceLog: Get the log for a specific trace. |
| [**listTraceEventLogs**](CandelaTracesApi.md#listTraceEventLogs) | **GET** /insights/api/candelatraces/{traceId}/events | [EARLY ACCESS] ListTraceEventLogs: Get the trace event logs for a specific trace. |
| [**listTraceLogs**](CandelaTracesApi.md#listTraceLogs) | **GET** /insights/api/candelatraces | [EARLY ACCESS] ListTraceLogs: Get the logs for traces. |



## getTraceDiagram

> TraceDiagramResponse getTraceDiagram(traceId)

[EARLY ACCESS] GetTraceDiagram: Get the diagram representation for a specific trace.

### Example

```java
import com.finbourne.sdk.services.insights.model.*;
import com.finbourne.sdk.services.insights.api.CandelaTracesApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class CandelaTracesApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        CandelaTracesApi apiInstance = apiFactory.build(CandelaTracesApi.class);
        String traceId = "traceId_example"; // String | The identifier of the trace.
        try {
            // uncomment the below to set overrides at the request level
            // TraceDiagramResponse result = apiInstance.getTraceDiagram(traceId).execute(opts);

            TraceDiagramResponse result = apiInstance.getTraceDiagram(traceId).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling CandelaTracesApi#getTraceDiagram");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```
### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **traceId** | **String**| The identifier of the trace. | |

### Return type

[**TraceDiagramResponse**](../model/TraceDiagramResponse.md)


### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## getTraceLog

> TraceLog getTraceLog(traceId)

[EARLY ACCESS] GetTraceLog: Get the log for a specific trace.

### Example

```java
import com.finbourne.sdk.services.insights.model.*;
import com.finbourne.sdk.services.insights.api.CandelaTracesApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class CandelaTracesApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        CandelaTracesApi apiInstance = apiFactory.build(CandelaTracesApi.class);
        String traceId = "traceId_example"; // String | The identifier of the request to obtain the log for.
        try {
            // uncomment the below to set overrides at the request level
            // TraceLog result = apiInstance.getTraceLog(traceId).execute(opts);

            TraceLog result = apiInstance.getTraceLog(traceId).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling CandelaTracesApi#getTraceLog");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```
### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **traceId** | **String**| The identifier of the request to obtain the log for. | |

### Return type

[**TraceLog**](../model/TraceLog.md)


### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## listTraceEventLogs

> ResourceListOfTraceEventLog listTraceEventLogs(traceId, page, lookback)

[EARLY ACCESS] ListTraceEventLogs: Get the trace event logs for a specific trace.

A page can hold fewer than 10,000 events while more follow; keep following &#x60;nextPage&#x60; until it is absent. When a page cannot be returned, the response&#39;s &#x60;name&#x60; and HTTP status say what the caller should do: - 400 &#x60;InvalidParameterValue&#x60;: the page token decodes but is not a valid token for this trace. Reload the trace from its first page. - 400 &#x60;InvalidRequestFailure&#x60;, with an entry for &#x60;page&#x60; in &#x60;errors&#x60;: the page token is not base64, or is longer than 4500 characters. Reload the trace from its first page. - 400 with an entry for &#x60;lookback&#x60;: the lookback is not a duration from &#x60;PT0S&#x60; up to 3 years, or was supplied with &#x60;page&#x60;. - 400 &#x60;SearchFailed&#x60;: the query timed out. Try again. - 5xx: the query could not be run. Try again. - 404 &#x60;LogNotFound&#x60;: the trace does not exist, or the caller may not view trace logs.

### Example

```java
import com.finbourne.sdk.services.insights.model.*;
import com.finbourne.sdk.services.insights.api.CandelaTracesApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class CandelaTracesApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        CandelaTracesApi apiInstance = apiFactory.build(CandelaTracesApi.class);
        String traceId = "traceId_example"; // String | The identifier of the request to obtain the log for.
        String page = "page_example"; // String | The page token returned as `nextPage` or `previousPage` by an earlier call for the same trace.
        String lookback = "lookback_example"; // String | Optional. Widens the search for the trace when its id does not start with the hour it was created in (`yyyyMMddHH`), as an ISO 8601 duration of whole units from `PT0S` up to 3 years (for example `PT24H`, `P30D` or `P3Y`; a year counts as 365 days and a month as 30 days). Defaults to 24 hours. Such a trace is looked for over the last 180 days and the lookback before them, and a trace created earlier than that is not found, so widen the lookback to see the recent events of a chat resumed long after it started. A trace whose id starts with its hour is looked for from that hour, whatever the lookback. Events are returned from an hour before the trace was created, over at most the last 180 days. Do not supply it with `page`: the page token keeps where the first page found the trace. Only applies when trace events are read directly from Trino; otherwise it is accepted and ignored.
        try {
            // uncomment the below to set overrides at the request level
            // ResourceListOfTraceEventLog result = apiInstance.listTraceEventLogs(traceId, page, lookback).execute(opts);

            ResourceListOfTraceEventLog result = apiInstance.listTraceEventLogs(traceId, page, lookback).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling CandelaTracesApi#listTraceEventLogs");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```
### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **traceId** | **String**| The identifier of the request to obtain the log for. | |
| **page** | **String**| The page token returned as &#x60;nextPage&#x60; or &#x60;previousPage&#x60; by an earlier call for the same trace. | [optional] |
| **lookback** | **String**| Optional. Widens the search for the trace when its id does not start with the hour it was created in (&#x60;yyyyMMddHH&#x60;), as an ISO 8601 duration of whole units from &#x60;PT0S&#x60; up to 3 years (for example &#x60;PT24H&#x60;, &#x60;P30D&#x60; or &#x60;P3Y&#x60;; a year counts as 365 days and a month as 30 days). Defaults to 24 hours. Such a trace is looked for over the last 180 days and the lookback before them, and a trace created earlier than that is not found, so widen the lookback to see the recent events of a chat resumed long after it started. A trace whose id starts with its hour is looked for from that hour, whatever the lookback. Events are returned from an hour before the trace was created, over at most the last 180 days. Do not supply it with &#x60;page&#x60;: the page token keeps where the first page found the trace. Only applies when trace events are read directly from Trino; otherwise it is accepted and ignored. | [optional] |

### Return type

[**ResourceListOfTraceEventLog**](../model/ResourceListOfTraceEventLog.md)


### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## listTraceLogs

> ResourceListOfTraceLog listTraceLogs(filter, sortBy, limit, page)

[EARLY ACCESS] ListTraceLogs: Get the logs for traces.

### Example

```java
import com.finbourne.sdk.services.insights.model.*;
import com.finbourne.sdk.services.insights.api.CandelaTracesApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class CandelaTracesApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        CandelaTracesApi apiInstance = apiFactory.build(CandelaTracesApi.class);
        String filter = "filter_example"; // String | Expression to filter the result set. Read more about [filtering results from LUSID](https://support.lusid.com/filtering-results-from-lusid).
        String sortBy = "sortBy_example"; // String | Order the results by these fields. Use the '-' sign to denote descending order e.g. -MyFieldName. Multiple fields can be denoted by a comma e.g. -MyFieldName,AnotherFieldName,-AFurtherFieldName
        Integer limit = 56; // Integer | When paginating, only return this number of records. The minimum value is 0 and the maximum is 10000.
        String page = "page_example"; // String | Encoded pagwwwwe string returned from a previous search result that will retrieve the next page of data. When this field is supplied, filter and sortby fields should not be supplied.
        try {
            // uncomment the below to set overrides at the request level
            // ResourceListOfTraceLog result = apiInstance.listTraceLogs(filter, sortBy, limit, page).execute(opts);

            ResourceListOfTraceLog result = apiInstance.listTraceLogs(filter, sortBy, limit, page).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling CandelaTracesApi#listTraceLogs");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```
### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **filter** | **String**| Expression to filter the result set. Read more about [filtering results from LUSID](https://support.lusid.com/filtering-results-from-lusid). | [optional] |
| **sortBy** | **String**| Order the results by these fields. Use the &#39;-&#39; sign to denote descending order e.g. -MyFieldName. Multiple fields can be denoted by a comma e.g. -MyFieldName,AnotherFieldName,-AFurtherFieldName | [optional] |
| **limit** | **Integer**| When paginating, only return this number of records. The minimum value is 0 and the maximum is 10000. | [optional] |
| **page** | **String**| Encoded pagwwwwe string returned from a previous search result that will retrieve the next page of data. When this field is supplied, filter and sortby fields should not be supplied. | [optional] |

### Return type

[**ResourceListOfTraceLog**](../model/ResourceListOfTraceLog.md)


### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)
