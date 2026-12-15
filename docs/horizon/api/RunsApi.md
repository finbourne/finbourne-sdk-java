# RunsApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**cancelInstance**](RunsApi.md#cancelInstance) | **PUT** /horizon/api/runs/cancel | [EXPERIMENTAL] CancelInstance: Cancels multiple instance executions. |
| [**getPartialInstrumentCounts**](RunsApi.md#getPartialInstrumentCounts) | **GET** /horizon/api/runs/{runId}/partial-instruments | [EXPERIMENTAL] GetPartialInstrumentCounts: Get the partial-instrument counts of a BlackRock Aladdin run |
| [**getRunResults**](RunsApi.md#getRunResults) | **GET** /horizon/api/runs | [EXPERIMENTAL] GetRunResults: Get run results |
| [**getWorkflowRunResults**](RunsApi.md#getWorkflowRunResults) | **GET** /horizon/api/runs/{runId}/workflow/results | [EXPERIMENTAL] GetWorkflowRunResults: Get the status and published result values of an integration run |
| [**rerunInstance**](RunsApi.md#rerunInstance) | **PUT** /horizon/api/runs/{runId}/rerun | [EXPERIMENTAL] RerunInstance: Reruns a single instance execution. |
| [**stopInstanceExecution**](RunsApi.md#stopInstanceExecution) | **PUT** /horizon/api/runs/{instanceId}/{runId}/stop | [EXPERIMENTAL] StopInstanceExecution: Stops a single instance execution. |



## cancelInstance

> IntegrationCancellationResponse cancelInstance(cancelRunRequest)

[EXPERIMENTAL] CancelInstance: Cancels multiple instance executions.

Cancels multiple execution instances of an integration. The execution instance must be queued, the user must be authenticated, entitled to call this method, and the user&#39;s domain must be licensed for the integration.

### Example

```java
import com.finbourne.sdk.services.horizon.model.*;
import com.finbourne.sdk.services.horizon.api.RunsApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class RunsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        RunsApi apiInstance = apiFactory.build(RunsApi.class);
        CancelRunRequest cancelRunRequest = new CancelRunRequest(); // CancelRunRequest | Contains the run identifiers and a message to be set e.g. \"b64135e7-98a0-41af-a845-d86167d54cc7\".
        try {
            // uncomment the below to set overrides at the request level
            // IntegrationCancellationResponse result = apiInstance.cancelInstance(cancelRunRequest).execute(opts);

            IntegrationCancellationResponse result = apiInstance.cancelInstance(cancelRunRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling RunsApi#cancelInstance");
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
| **cancelRunRequest** | [**CancelRunRequest**](../model/CancelRunRequest.md)| Contains the run identifiers and a message to be set e.g. \&quot;b64135e7-98a0-41af-a845-d86167d54cc7\&quot;. | |

### Return type

[**IntegrationCancellationResponse**](../model/IntegrationCancellationResponse.md)


### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Some or all of the instances requested were cancelled. |  -  |
| **400** | The details of the input related failure |  -  |
| **404** | None of the executions does not exist. |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## getPartialInstrumentCounts

> PartialInstrumentCountsResponse getPartialInstrumentCounts(runId)

[EXPERIMENTAL] GetPartialInstrumentCounts: Get the partial-instrument counts of a BlackRock Aladdin run

Reports how many partial instruments the run detected, and how many of them the end-of-run resolution pass resolved, failed to resolve, or has still to process. The user must be authenticated, entitled to call this method, and the user&#39;s domain must be licensed for the integration.

### Example

```java
import com.finbourne.sdk.services.horizon.model.*;
import com.finbourne.sdk.services.horizon.api.RunsApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class RunsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        RunsApi apiInstance = apiFactory.build(RunsApi.class);
        String runId = "runId_example"; // String | Run identifier e.g. \"b64135e7-98a0-41af-a845-d86167d54cc7\".
        try {
            // uncomment the below to set overrides at the request level
            // PartialInstrumentCountsResponse result = apiInstance.getPartialInstrumentCounts(runId).execute(opts);

            PartialInstrumentCountsResponse result = apiInstance.getPartialInstrumentCounts(runId).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling RunsApi#getPartialInstrumentCounts");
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
| **runId** | **String**| Run identifier e.g. \&quot;b64135e7-98a0-41af-a845-d86167d54cc7\&quot;. | |

### Return type

[**PartialInstrumentCountsResponse**](../model/PartialInstrumentCountsResponse.md)


### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The run&#39;s partial-instrument counts. |  -  |
| **400** | The details of the input related failure |  -  |
| **404** | The run does not exist. |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## getRunResults

> PagedResourceListOfIntegrationRunResponse getRunResults(filter, sortBy, limit, pageToken)

[EXPERIMENTAL] GetRunResults: Get run results

Get run results

### Example

```java
import com.finbourne.sdk.services.horizon.model.*;
import com.finbourne.sdk.services.horizon.api.RunsApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class RunsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        RunsApi apiInstance = apiFactory.build(RunsApi.class);
        String filter = "filter_example"; // String | Expression to filter the result set.
        List<String> sortBy = Arrays.asList(); // List<String> | A list of field names or properties to sort by, each suffixed by \" ASC\" or \" DESC\". Defaults to runs not yet started first, then the most recently started. A run that ended without starting is placed by its end time.
        Integer limit = 100; // Integer | When paginating, limit the results to this number.
        String pageToken = ""; // String | The pagination token to use to continue listing integration runs; this value is returned from             the previous call. If a pagination token is provided, the <i>sortBy</i> and <i>filter</i> fields must not have changed since the original request.
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfIntegrationRunResponse result = apiInstance.getRunResults(filter, sortBy, limit, pageToken).execute(opts);

            PagedResourceListOfIntegrationRunResponse result = apiInstance.getRunResults(filter, sortBy, limit, pageToken).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling RunsApi#getRunResults");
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
| **filter** | **String**| Expression to filter the result set. | [optional] |
| **sortBy** | [**List&lt;String&gt;**](../model/String.md)| A list of field names or properties to sort by, each suffixed by \&quot; ASC\&quot; or \&quot; DESC\&quot;. Defaults to runs not yet started first, then the most recently started. A run that ended without starting is placed by its end time. | [optional] |
| **limit** | **Integer**| When paginating, limit the results to this number. | [optional] [default to 100] |
| **pageToken** | **String**| The pagination token to use to continue listing integration runs; this value is returned from             the previous call. If a pagination token is provided, the &lt;i&gt;sortBy&lt;/i&gt; and &lt;i&gt;filter&lt;/i&gt; fields must not have changed since the original request. | [optional] [default to ] |

### Return type

[**PagedResourceListOfIntegrationRunResponse**](../model/PagedResourceListOfIntegrationRunResponse.md)


### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | The details of the input related failure |  -  |
| **404** | Not Found |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## getWorkflowRunResults

> WorkflowRunResultsResponse getWorkflowRunResults(runId)

[EXPERIMENTAL] GetWorkflowRunResults: Get the status and published result values of an integration run

Returns the run&#39;s status alongside the result values the run published, so a caller waiting on an integration it started can poll one route rather than combining a status call with a results call. The response carries one entry per field the instance declares, matching the shape the instance reported when the caller discovered it, and a declared field the run published nothing for carries a null value. The user must be authenticated, entitled to call this method, and the user&#39;s domain must be licensed for the integration.

### Example

```java
import com.finbourne.sdk.services.horizon.model.*;
import com.finbourne.sdk.services.horizon.api.RunsApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class RunsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        RunsApi apiInstance = apiFactory.build(RunsApi.class);
        String runId = "runId_example"; // String | Run identifier e.g. \"b64135e7-98a0-41af-a845-d86167d54cc7\".
        try {
            // uncomment the below to set overrides at the request level
            // WorkflowRunResultsResponse result = apiInstance.getWorkflowRunResults(runId).execute(opts);

            WorkflowRunResultsResponse result = apiInstance.getWorkflowRunResults(runId).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling RunsApi#getWorkflowRunResults");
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
| **runId** | **String**| Run identifier e.g. \&quot;b64135e7-98a0-41af-a845-d86167d54cc7\&quot;. | |

### Return type

[**WorkflowRunResultsResponse**](../model/WorkflowRunResultsResponse.md)


### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The run status and its published result values. |  -  |
| **400** | The details of the input related failure |  -  |
| **404** | The run does not exist. |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## rerunInstance

> IntegrationRerunResponse rerunInstance(runId)

[EXPERIMENTAL] RerunInstance: Reruns a single instance execution.

Reruns an execution instance of an integration. The user must be authenticated, entitled to call this method, and the user&#39;s domain must be licensed for the integration.

### Example

```java
import com.finbourne.sdk.services.horizon.model.*;
import com.finbourne.sdk.services.horizon.api.RunsApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class RunsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        RunsApi apiInstance = apiFactory.build(RunsApi.class);
        String runId = "runId_example"; // String | Run identifier e.g. \"b64135e7-98a0-41af-a845-d86167d54cc7\".
        try {
            // uncomment the below to set overrides at the request level
            // IntegrationRerunResponse result = apiInstance.rerunInstance(runId).execute(opts);

            IntegrationRerunResponse result = apiInstance.rerunInstance(runId).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling RunsApi#rerunInstance");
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
| **runId** | **String**| Run identifier e.g. \&quot;b64135e7-98a0-41af-a845-d86167d54cc7\&quot;. | |

### Return type

[**IntegrationRerunResponse**](../model/IntegrationRerunResponse.md)


### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The instance was rerun. |  -  |
| **400** | The details of the input related failure |  -  |
| **404** | The execution does not exist. |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## stopInstanceExecution

> Object stopInstanceExecution(instanceId, runId)

[EXPERIMENTAL] StopInstanceExecution: Stops a single instance execution.

Stops an execution instance of an External Client Application integration type. The execution instance must be started, the user must be authenticated, entitled to call this method, and the user&#39;s domain must be licensed for the integration.

### Example

```java
import com.finbourne.sdk.services.horizon.model.*;
import com.finbourne.sdk.services.horizon.api.RunsApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class RunsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        RunsApi apiInstance = apiFactory.build(RunsApi.class);
        String instanceId = "instanceId_example"; // String | 
        String runId = "runId_example"; // String | Run identifier e.g. \"b64135e7-98a0-41af-a845-d86167d54cc7\".
        try {
            // uncomment the below to set overrides at the request level
            // Object result = apiInstance.stopInstanceExecution(instanceId, runId).execute(opts);

            Object result = apiInstance.stopInstanceExecution(instanceId, runId).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling RunsApi#stopInstanceExecution");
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
| **instanceId** | **String**|  | |
| **runId** | **String**| Run identifier e.g. \&quot;b64135e7-98a0-41af-a845-d86167d54cc7\&quot;. | |

### Return type

**Object**


### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The instance was stopped. |  -  |
| **400** | The details of the input related failure |  -  |
| **404** | The execution does not exist. |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)
