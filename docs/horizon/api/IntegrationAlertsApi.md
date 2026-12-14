# IntegrationAlertsApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**acknowledgeAlert**](IntegrationAlertsApi.md#acknowledgeAlert) | **POST** /horizon/api/integrations/alerts/{alertId}/acknowledge | [EXPERIMENTAL] AcknowledgeAlert: Acknowledge an alert |
| [**dismissAlert**](IntegrationAlertsApi.md#dismissAlert) | **POST** /horizon/api/integrations/alerts/{alertId}/dismiss | [EXPERIMENTAL] DismissAlert: Dismiss an alert |
| [**listAlerts**](IntegrationAlertsApi.md#listAlerts) | **GET** /horizon/api/integrations/alerts | [EXPERIMENTAL] ListAlerts: List open alerts |
| [**snoozeAlert**](IntegrationAlertsApi.md#snoozeAlert) | **POST** /horizon/api/integrations/alerts/{alertId}/snooze | [EXPERIMENTAL] SnoozeAlert: Snooze an alert |



## acknowledgeAlert

> IntegrationAlertResponse acknowledgeAlert(alertId, alertNoteRequest)

[EXPERIMENTAL] AcknowledgeAlert: Acknowledge an alert

Marks the alert as seen by the caller. It stays open until its condition clears or it is dismissed, but it is not notified again. The user must be entitled to acknowledge alerts on the instance&#39;s integration.

### Example

```java
import com.finbourne.sdk.services.horizon.model.*;
import com.finbourne.sdk.services.horizon.api.IntegrationAlertsApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class IntegrationAlertsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        IntegrationAlertsApi apiInstance = apiFactory.build(IntegrationAlertsApi.class);
        Long alertId = 56L; // Long | The alert's identifier, as returned by the list.
        AlertNoteRequest alertNoteRequest = new AlertNoteRequest(); // AlertNoteRequest | An optional note on why.
        try {
            // uncomment the below to set overrides at the request level
            // IntegrationAlertResponse result = apiInstance.acknowledgeAlert(alertId, alertNoteRequest).execute(opts);

            IntegrationAlertResponse result = apiInstance.acknowledgeAlert(alertId, alertNoteRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling IntegrationAlertsApi#acknowledgeAlert");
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
| **alertId** | **Long**| The alert&#39;s identifier, as returned by the list. | |
| **alertNoteRequest** | [**AlertNoteRequest**](../model/AlertNoteRequest.md)| An optional note on why. | [optional] |

### Return type

[**IntegrationAlertResponse**](../model/IntegrationAlertResponse.md)


### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | The details of the input related failure |  -  |
| **404** | The alert does not exist. |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## dismissAlert

> IntegrationAlertResponse dismissAlert(alertId, alertNoteRequest)

[EXPERIMENTAL] DismissAlert: Dismiss an alert

Resolves the alert by hand with the reason ManualDismiss. The condition is not re-raised for the same occurrence. The user must be entitled to dismiss alerts on the instance&#39;s integration.

### Example

```java
import com.finbourne.sdk.services.horizon.model.*;
import com.finbourne.sdk.services.horizon.api.IntegrationAlertsApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class IntegrationAlertsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        IntegrationAlertsApi apiInstance = apiFactory.build(IntegrationAlertsApi.class);
        Long alertId = 56L; // Long | The alert's identifier, as returned by the list.
        AlertNoteRequest alertNoteRequest = new AlertNoteRequest(); // AlertNoteRequest | An optional note on why.
        try {
            // uncomment the below to set overrides at the request level
            // IntegrationAlertResponse result = apiInstance.dismissAlert(alertId, alertNoteRequest).execute(opts);

            IntegrationAlertResponse result = apiInstance.dismissAlert(alertId, alertNoteRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling IntegrationAlertsApi#dismissAlert");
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
| **alertId** | **Long**| The alert&#39;s identifier, as returned by the list. | |
| **alertNoteRequest** | [**AlertNoteRequest**](../model/AlertNoteRequest.md)| An optional note on why. | [optional] |

### Return type

[**IntegrationAlertResponse**](../model/IntegrationAlertResponse.md)


### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | The details of the input related failure |  -  |
| **404** | The alert does not exist. |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## listAlerts

> PagedResourceListOfIntegrationAlertResponse listAlerts(integrationTypes, ruleTypes, severities, instanceId, includeSnoozed, limit, page)

[EXPERIMENTAL] ListAlerts: List open alerts

Returns the open alerts on the instances of every integration the caller may read alerts for, most severe and most recent first, one page at a time. Resolved alerts are not returned.

### Example

```java
import com.finbourne.sdk.services.horizon.model.*;
import com.finbourne.sdk.services.horizon.api.IntegrationAlertsApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class IntegrationAlertsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        IntegrationAlertsApi apiInstance = apiFactory.build(IntegrationAlertsApi.class);
        List<String> integrationTypes = Arrays.asList(); // List<String> | Only alerts on instances of these integration types.
        List<String> ruleTypes = Arrays.asList(); // List<String> | Only alerts raised by these rule types, e.g. MustStartBy.
        List<String> severities = Arrays.asList(); // List<String> | Only alerts at these severities, e.g. Critical or High.
        String instanceId = "instanceId_example"; // String | Only alerts on this instance.
        Boolean includeSnoozed = false; // Boolean | Also return alerts whose rule on the instance is under a snooze. False when omitted.
        Integer limit = 100; // Integer | When paginating, limit the results to this number. 100 when omitted, and at most 500.
        String page = ""; // String | The pagination token from the previous response; the filters must be unchanged.
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfIntegrationAlertResponse result = apiInstance.listAlerts(integrationTypes, ruleTypes, severities, instanceId, includeSnoozed, limit, page).execute(opts);

            PagedResourceListOfIntegrationAlertResponse result = apiInstance.listAlerts(integrationTypes, ruleTypes, severities, instanceId, includeSnoozed, limit, page).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling IntegrationAlertsApi#listAlerts");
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
| **integrationTypes** | [**List&lt;String&gt;**](../model/String.md)| Only alerts on instances of these integration types. | [optional] |
| **ruleTypes** | [**List&lt;String&gt;**](../model/String.md)| Only alerts raised by these rule types, e.g. MustStartBy. | [optional] |
| **severities** | [**List&lt;String&gt;**](../model/String.md)| Only alerts at these severities, e.g. Critical or High. | [optional] |
| **instanceId** | **String**| Only alerts on this instance. | [optional] |
| **includeSnoozed** | **Boolean**| Also return alerts whose rule on the instance is under a snooze. False when omitted. | [optional] [default to false] |
| **limit** | **Integer**| When paginating, limit the results to this number. 100 when omitted, and at most 500. | [optional] [default to 100] |
| **page** | **String**| The pagination token from the previous response; the filters must be unchanged. | [optional] [default to ] |

### Return type

[**PagedResourceListOfIntegrationAlertResponse**](../model/PagedResourceListOfIntegrationAlertResponse.md)


### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## snoozeAlert

> IntegrationAlertResponse snoozeAlert(alertId, alertSnoozeRequest)

[EXPERIMENTAL] SnoozeAlert: Snooze an alert

Silences the alert, and any new alert of the same rule on the same instance, until the given instant, which must be in the future and at most 30 days away. The alert stays open and is hidden from the list unless snoozed alerts are asked for. The user must be entitled to snooze alerts on the instance&#39;s integration.

### Example

```java
import com.finbourne.sdk.services.horizon.model.*;
import com.finbourne.sdk.services.horizon.api.IntegrationAlertsApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class IntegrationAlertsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        IntegrationAlertsApi apiInstance = apiFactory.build(IntegrationAlertsApi.class);
        Long alertId = 56L; // Long | The alert's identifier, as returned by the list.
        AlertSnoozeRequest alertSnoozeRequest = new AlertSnoozeRequest(); // AlertSnoozeRequest | When the snooze ends and an optional note on why.
        try {
            // uncomment the below to set overrides at the request level
            // IntegrationAlertResponse result = apiInstance.snoozeAlert(alertId, alertSnoozeRequest).execute(opts);

            IntegrationAlertResponse result = apiInstance.snoozeAlert(alertId, alertSnoozeRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling IntegrationAlertsApi#snoozeAlert");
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
| **alertId** | **Long**| The alert&#39;s identifier, as returned by the list. | |
| **alertSnoozeRequest** | [**AlertSnoozeRequest**](../model/AlertSnoozeRequest.md)| When the snooze ends and an optional note on why. | |

### Return type

[**IntegrationAlertResponse**](../model/IntegrationAlertResponse.md)


### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | The details of the input related failure |  -  |
| **404** | The alert does not exist. |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)
