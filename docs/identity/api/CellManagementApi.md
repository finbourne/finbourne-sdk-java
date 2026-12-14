# CellManagementApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**acceptCellAttachment**](CellManagementApi.md#acceptCellAttachment) | **POST** /identity/api/cellmanagement/acceptattachment | [EARLY ACCESS] AcceptCellAttachment: Accept (or retry) a cell attachment |
| [**detachParentCell**](CellManagementApi.md#detachParentCell) | **PUT** /identity/api/cellmanagement/detach | [EARLY ACCESS] DetachParentCell: Detach this cell from its parent |
| [**getCellParentStatus**](CellManagementApi.md#getCellParentStatus) | **GET** /identity/api/cellmanagement/parentcell | [EARLY ACCESS] GetCellParentStatus: Get cell parent status |
| [**refuseCellAttachment**](CellManagementApi.md#refuseCellAttachment) | **POST** /identity/api/cellmanagement/refuseattachment | [EARLY ACCESS] RefuseCellAttachment: Refuse a Proposed cell attachment |
| [**removePrimaryDomain**](CellManagementApi.md#removePrimaryDomain) | **DELETE** /identity/api/cellmanagement/primarydomain | [EARLY ACCESS] RemovePrimaryDomain: Remove primary domain |
| [**rotateAttachingKey**](CellManagementApi.md#rotateAttachingKey) | **PUT** /identity/api/cellmanagement/attachingkey/rotate | [EARLY ACCESS] RotateAttachingKey: Rotate the stored Attaching Key on an Attached cell |
| [**rotateDomainKeys**](CellManagementApi.md#rotateDomainKeys) | **POST** /identity/api/cellmanagement/rotatedomainkeys | [EARLY ACCESS] RotateDomainKeys: Rotate the keys this cell&#39;s domains use with the parent admin portal |
| [**setAttachingKey**](CellManagementApi.md#setAttachingKey) | **PUT** /identity/api/cellmanagement/attachingkey | [EARLY ACCESS] SetAttachingKey: Store the Attaching Key pasted from the parent admin portal |
| [**setParentCell**](CellManagementApi.md#setParentCell) | **PUT** /identity/api/cellmanagement/parentcell | [EARLY ACCESS] SetParentCell: Set parent cell |
| [**setPrimaryDomain**](CellManagementApi.md#setPrimaryDomain) | **PUT** /identity/api/cellmanagement/primarydomain | [EARLY ACCESS] SetPrimaryDomain: Set primary domain |



## acceptCellAttachment

> CellParentStatusResponse acceptCellAttachment()

[EARLY ACCESS] AcceptCellAttachment: Accept (or retry) a cell attachment

Confirms a Proposed attachment, or retries one that previously failed, and registers the cell with the parent admin domain. The cell must be &#x60;Proposed&#x60; (with an Attaching Key already set through &#x60;SetAttachingKey&#x60;) or &#x60;Failed&#x60;. A retry resumes from the last completed registration step, so it is safe to call repeatedly after a failure. To abandon a failed attempt instead, call &#x60;DetachParentCell&#x60;. Only the designated primary domain may call this. Requires JWT authentication.

### Example

```java
import com.finbourne.sdk.services.identity.model.*;
import com.finbourne.sdk.services.identity.api.CellManagementApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class CellManagementApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        CellManagementApi apiInstance = apiFactory.build(CellManagementApi.class);
        try {
            // uncomment the below to set overrides at the request level
            // CellParentStatusResponse result = apiInstance.acceptCellAttachment().execute(opts);

            CellParentStatusResponse result = apiInstance.acceptCellAttachment().execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling CellManagementApi#acceptCellAttachment");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```
### Parameters

This endpoint does not need any parameter.

### Return type

[**CellParentStatusResponse**](../model/CellParentStatusResponse.md)


### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated cell parent status |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## detachParentCell

> CellParentStatusResponse detachParentCell(detachParentCellRequest)

[EARLY ACCESS] DetachParentCell: Detach this cell from its parent

Double-invoke pattern. The first call with &#x60;Confirm&#x3D;false&#x60; moves the cell to Detaching; the second call with &#x60;Confirm&#x3D;true&#x60; detaches it: the parent admin domain&#39;s access to this cell is revoked, the stored Attaching Key is deleted, and the parent admin domain is notified where possible. The cell must be &#x60;Attached&#x60;, &#x60;Attaching&#x60;, &#x60;Failed&#x60; or &#x60;Detaching&#x60;. To retry a Failed attachment instead of abandoning it, call &#x60;AcceptCellAttachment&#x60;. Only the designated primary domain may call this. Requires JWT authentication.

### Example

```java
import com.finbourne.sdk.services.identity.model.*;
import com.finbourne.sdk.services.identity.api.CellManagementApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class CellManagementApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        CellManagementApi apiInstance = apiFactory.build(CellManagementApi.class);
        DetachParentCellRequest detachParentCellRequest = new DetachParentCellRequest(); // DetachParentCellRequest | 
        try {
            // uncomment the below to set overrides at the request level
            // CellParentStatusResponse result = apiInstance.detachParentCell(detachParentCellRequest).execute(opts);

            CellParentStatusResponse result = apiInstance.detachParentCell(detachParentCellRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling CellManagementApi#detachParentCell");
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
| **detachParentCellRequest** | [**DetachParentCellRequest**](../model/DetachParentCellRequest.md)|  | |

### Return type

[**CellParentStatusResponse**](../model/CellParentStatusResponse.md)


### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated cell parent status |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## getCellParentStatus

> CellParentStatusResponse getCellParentStatus()

[EARLY ACCESS] GetCellParentStatus: Get cell parent status

Returns the current cell parent relationship status including primary domain, admin domain name, and attachment status.

### Example

```java
import com.finbourne.sdk.services.identity.model.*;
import com.finbourne.sdk.services.identity.api.CellManagementApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class CellManagementApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        CellManagementApi apiInstance = apiFactory.build(CellManagementApi.class);
        try {
            // uncomment the below to set overrides at the request level
            // CellParentStatusResponse result = apiInstance.getCellParentStatus().execute(opts);

            CellParentStatusResponse result = apiInstance.getCellParentStatus().execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling CellManagementApi#getCellParentStatus");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```
### Parameters

This endpoint does not need any parameter.

### Return type

[**CellParentStatusResponse**](../model/CellParentStatusResponse.md)


### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The cell parent status |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## refuseCellAttachment

> CellParentStatusResponse refuseCellAttachment()

[EARLY ACCESS] RefuseCellAttachment: Refuse a Proposed cell attachment

Rejects a Proposed attachment, deletes the stored Attaching Key, and returns the cell to Standalone. Only the designated primary domain may call this. Requires JWT authentication.

### Example

```java
import com.finbourne.sdk.services.identity.model.*;
import com.finbourne.sdk.services.identity.api.CellManagementApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class CellManagementApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        CellManagementApi apiInstance = apiFactory.build(CellManagementApi.class);
        try {
            // uncomment the below to set overrides at the request level
            // CellParentStatusResponse result = apiInstance.refuseCellAttachment().execute(opts);

            CellParentStatusResponse result = apiInstance.refuseCellAttachment().execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling CellManagementApi#refuseCellAttachment");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```
### Parameters

This endpoint does not need any parameter.

### Return type

[**CellParentStatusResponse**](../model/CellParentStatusResponse.md)


### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated cell parent status |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## removePrimaryDomain

> CellParentStatusResponse removePrimaryDomain()

[EARLY ACCESS] RemovePrimaryDomain: Remove primary domain

Removes the primary domain designation for this cell. Only the current primary domain or FINBOURNE staff can perform this. Requires JWT authentication (PAT tokens are rejected).

### Example

```java
import com.finbourne.sdk.services.identity.model.*;
import com.finbourne.sdk.services.identity.api.CellManagementApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class CellManagementApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        CellManagementApi apiInstance = apiFactory.build(CellManagementApi.class);
        try {
            // uncomment the below to set overrides at the request level
            // CellParentStatusResponse result = apiInstance.removePrimaryDomain().execute(opts);

            CellParentStatusResponse result = apiInstance.removePrimaryDomain().execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling CellManagementApi#removePrimaryDomain");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```
### Parameters

This endpoint does not need any parameter.

### Return type

[**CellParentStatusResponse**](../model/CellParentStatusResponse.md)


### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated cell parent status |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## rotateAttachingKey

> CellParentStatusResponse rotateAttachingKey(rotateAttachingKeyRequest)

[EARLY ACCESS] RotateAttachingKey: Rotate the stored Attaching Key on an Attached cell

Replaces the stored Attaching Key with a new one issued by the parent admin portal, for example after the key has been refreshed there. The cell&#39;s attachment status and parent admin domain are unchanged. The cell must currently be &#x60;Attached&#x60;. Only the designated primary domain may call this. Requires JWT authentication (PAT tokens are rejected).

### Example

```java
import com.finbourne.sdk.services.identity.model.*;
import com.finbourne.sdk.services.identity.api.CellManagementApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class CellManagementApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        CellManagementApi apiInstance = apiFactory.build(CellManagementApi.class);
        RotateAttachingKeyRequest rotateAttachingKeyRequest = new RotateAttachingKeyRequest(); // RotateAttachingKeyRequest | 
        try {
            // uncomment the below to set overrides at the request level
            // CellParentStatusResponse result = apiInstance.rotateAttachingKey(rotateAttachingKeyRequest).execute(opts);

            CellParentStatusResponse result = apiInstance.rotateAttachingKey(rotateAttachingKeyRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling CellManagementApi#rotateAttachingKey");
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
| **rotateAttachingKeyRequest** | [**RotateAttachingKeyRequest**](../model/RotateAttachingKeyRequest.md)|  | |

### Return type

[**CellParentStatusResponse**](../model/CellParentStatusResponse.md)


### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated cell parent status |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## rotateDomainKeys

> CellParentStatusResponse rotateDomainKeys()

[EARLY ACCESS] RotateDomainKeys: Rotate the keys this cell&#39;s domains use with the parent admin portal

Schedules every key that this cell&#39;s domains use to authenticate with the parent admin portal for replacement, whatever its expiry date. Replacement happens asynchronously, within about an hour of the call, and each new key is sent to the parent admin portal. Use this when a key may have been compromised, or when the parent admin portal no longer holds a domain&#39;s current key. The cell must currently be &#x60;Attached&#x60;. Only the designated primary domain may call this. Requires JWT authentication (PAT tokens are rejected).

### Example

```java
import com.finbourne.sdk.services.identity.model.*;
import com.finbourne.sdk.services.identity.api.CellManagementApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class CellManagementApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        CellManagementApi apiInstance = apiFactory.build(CellManagementApi.class);
        try {
            // uncomment the below to set overrides at the request level
            // CellParentStatusResponse result = apiInstance.rotateDomainKeys().execute(opts);

            CellParentStatusResponse result = apiInstance.rotateDomainKeys().execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling CellManagementApi#rotateDomainKeys");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```
### Parameters

This endpoint does not need any parameter.

### Return type

[**CellParentStatusResponse**](../model/CellParentStatusResponse.md)


### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The cell parent status |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## setAttachingKey

> CellParentStatusResponse setAttachingKey(setAttachingKeyRequest)

[EARLY ACCESS] SetAttachingKey: Store the Attaching Key pasted from the parent admin portal

Stores the Attaching Key issued by the parent admin portal and records a Proposed attachment to the given parent admin domain. Only the designated primary domain may call this. Requires JWT authentication (PAT tokens are rejected).

### Example

```java
import com.finbourne.sdk.services.identity.model.*;
import com.finbourne.sdk.services.identity.api.CellManagementApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class CellManagementApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        CellManagementApi apiInstance = apiFactory.build(CellManagementApi.class);
        SetAttachingKeyRequest setAttachingKeyRequest = new SetAttachingKeyRequest(); // SetAttachingKeyRequest | 
        try {
            // uncomment the below to set overrides at the request level
            // CellParentStatusResponse result = apiInstance.setAttachingKey(setAttachingKeyRequest).execute(opts);

            CellParentStatusResponse result = apiInstance.setAttachingKey(setAttachingKeyRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling CellManagementApi#setAttachingKey");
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
| **setAttachingKeyRequest** | [**SetAttachingKeyRequest**](../model/SetAttachingKeyRequest.md)|  | |

### Return type

[**CellParentStatusResponse**](../model/CellParentStatusResponse.md)


### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated cell parent status |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## setParentCell

> CellParentStatusResponse setParentCell(setParentCellRequest)

[EARLY ACCESS] SetParentCell: Set parent cell

Sets the parent cell for this cell. Uses a double-invoke pattern: first call (confirm&#x3D;false) sets status to Proposed, second call (confirm&#x3D;true) transitions to Attaching. Only the designated primary domain can call this. Requires JWT authentication (PAT tokens are rejected).

### Example

```java
import com.finbourne.sdk.services.identity.model.*;
import com.finbourne.sdk.services.identity.api.CellManagementApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class CellManagementApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        CellManagementApi apiInstance = apiFactory.build(CellManagementApi.class);
        SetParentCellRequest setParentCellRequest = new SetParentCellRequest(); // SetParentCellRequest | 
        try {
            // uncomment the below to set overrides at the request level
            // CellParentStatusResponse result = apiInstance.setParentCell(setParentCellRequest).execute(opts);

            CellParentStatusResponse result = apiInstance.setParentCell(setParentCellRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling CellManagementApi#setParentCell");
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
| **setParentCellRequest** | [**SetParentCellRequest**](../model/SetParentCellRequest.md)|  | |

### Return type

[**CellParentStatusResponse**](../model/CellParentStatusResponse.md)


### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated cell parent status |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## setPrimaryDomain

> CellParentStatusResponse setPrimaryDomain()

[EARLY ACCESS] SetPrimaryDomain: Set primary domain

Designates the calling domain as the primary domain for this cell. Requires JWT authentication (PAT tokens are rejected).

### Example

```java
import com.finbourne.sdk.services.identity.model.*;
import com.finbourne.sdk.services.identity.api.CellManagementApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class CellManagementApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        CellManagementApi apiInstance = apiFactory.build(CellManagementApi.class);
        try {
            // uncomment the below to set overrides at the request level
            // CellParentStatusResponse result = apiInstance.setPrimaryDomain().execute(opts);

            CellParentStatusResponse result = apiInstance.setPrimaryDomain().execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling CellManagementApi#setPrimaryDomain");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```
### Parameters

This endpoint does not need any parameter.

### Return type

[**CellParentStatusResponse**](../model/CellParentStatusResponse.md)


### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated cell parent status |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)
