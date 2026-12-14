# IdentityProviderApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**addSamlConfiguration**](IdentityProviderApi.md#addSamlConfiguration) | **PUT** /identity/api/identityprovider/saml | [EXPERIMENTAL] AddSamlConfiguration: Add SAML configuration |
| [**addScim**](IdentityProviderApi.md#addScim) | **PUT** /identity/api/identityprovider/scim | AddScim: Add SCIM |
| [**getSamlConfiguration**](IdentityProviderApi.md#getSamlConfiguration) | **GET** /identity/api/identityprovider/saml | [EXPERIMENTAL] GetSamlConfiguration: Get SAML configuration |
| [**getScim**](IdentityProviderApi.md#getScim) | **GET** /identity/api/identityprovider/scim | GetScim: Get SCIM status |
| [**removeSamlConfiguration**](IdentityProviderApi.md#removeSamlConfiguration) | **DELETE** /identity/api/identityprovider/saml | [EXPERIMENTAL] RemoveSamlConfiguration: Remove SAML configuration |
| [**removeScim**](IdentityProviderApi.md#removeScim) | **DELETE** /identity/api/identityprovider/scim | RemoveScim: Remove SCIM |
| [**startSamlConfiguration**](IdentityProviderApi.md#startSamlConfiguration) | **POST** /identity/api/identityprovider/saml/$start | [EXPERIMENTAL] StartSamlConfiguration: Start SAML configuration |



## addSamlConfiguration

> SamlConfigurationResponse addSamlConfiguration(addSamlConfigurationRequest)

[EXPERIMENTAL] AddSamlConfiguration: Add SAML configuration

Creates or updates the SAML configuration. The X509 certificate is required when SAML is first configured with the identity provider&#39;s own values, and when they replace placeholder values (Connect), where it must be the identity provider&#39;s own certificate rather than the one saved with the placeholder values. When updating the identity provider&#39;s own values, omit the certificate to keep the current one, or provide a different certificate to rotate it. Placeholder values are always saved with a new certificate whose private key is discarded, and any certificate sent with them is ignored. The issuer and login URL must both be placeholder values or both be the identity provider&#39;s own values. The previous certificate is deleted once the new one is in use

### Example

```java
import com.finbourne.sdk.services.identity.model.*;
import com.finbourne.sdk.services.identity.api.IdentityProviderApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class IdentityProviderApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        IdentityProviderApi apiInstance = apiFactory.build(IdentityProviderApi.class);
        AddSamlConfigurationRequest addSamlConfigurationRequest = new AddSamlConfigurationRequest(); // AddSamlConfigurationRequest | The SAML configuration
        try {
            // uncomment the below to set overrides at the request level
            // SamlConfigurationResponse result = apiInstance.addSamlConfiguration(addSamlConfigurationRequest).execute(opts);

            SamlConfigurationResponse result = apiInstance.addSamlConfiguration(addSamlConfigurationRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling IdentityProviderApi#addSamlConfiguration");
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
| **addSamlConfigurationRequest** | [**AddSamlConfigurationRequest**](../model/AddSamlConfigurationRequest.md)| The SAML configuration | [optional] |

### Return type

[**SamlConfigurationResponse**](../model/SamlConfigurationResponse.md)


### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | The created or updated SAML configuration |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## addScim

> AddScimResponse addScim(apiTokenAction, oldApiTokenDeactivation)

AddScim: Add SCIM

Generates an API token to be used for SCIM

### Example

```java
import com.finbourne.sdk.services.identity.model.*;
import com.finbourne.sdk.services.identity.api.IdentityProviderApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class IdentityProviderApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        IdentityProviderApi apiInstance = apiFactory.build(IdentityProviderApi.class);
        String apiTokenAction = "apiTokenAction_example"; // String | The action to take. For the API token. Defaults to \"ensure\"
        OffsetDateTime oldApiTokenDeactivation = OffsetDateTime.now(); // OffsetDateTime | Optional deactivation date for the old API token. Only used if apiTokenAction is \"regenerate\"
        try {
            // uncomment the below to set overrides at the request level
            // AddScimResponse result = apiInstance.addScim(apiTokenAction, oldApiTokenDeactivation).execute(opts);

            AddScimResponse result = apiInstance.addScim(apiTokenAction, oldApiTokenDeactivation).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling IdentityProviderApi#addScim");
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
| **apiTokenAction** | **String**| The action to take. For the API token. Defaults to \&quot;ensure\&quot; | [optional] |
| **oldApiTokenDeactivation** | **OffsetDateTime**| Optional deactivation date for the old API token. Only used if apiTokenAction is \&quot;regenerate\&quot; | [optional] |

### Return type

[**AddScimResponse**](../model/AddScimResponse.md)


### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The base URL and API token to be used |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## getSamlConfiguration

> SamlConfigurationResponse getSamlConfiguration()

[EXPERIMENTAL] GetSamlConfiguration: Get SAML configuration

Gets the SAML configuration of the domain, including the details of LUSID as the service provider to enter into the identity provider

### Example

```java
import com.finbourne.sdk.services.identity.model.*;
import com.finbourne.sdk.services.identity.api.IdentityProviderApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class IdentityProviderApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        IdentityProviderApi apiInstance = apiFactory.build(IdentityProviderApi.class);
        try {
            // uncomment the below to set overrides at the request level
            // SamlConfigurationResponse result = apiInstance.getSamlConfiguration().execute(opts);

            SamlConfigurationResponse result = apiInstance.getSamlConfiguration().execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling IdentityProviderApi#getSamlConfiguration");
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

[**SamlConfigurationResponse**](../model/SamlConfigurationResponse.md)


### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The SAML configuration |  -  |
| **404** | No SAML configuration exists for the domain |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## getScim

> ScimStatusResponse getScim()

GetScim: Get SCIM status

Gets whether SCIM is enabled for the domain. The API token itself is never returned

### Example

```java
import com.finbourne.sdk.services.identity.model.*;
import com.finbourne.sdk.services.identity.api.IdentityProviderApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class IdentityProviderApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        IdentityProviderApi apiInstance = apiFactory.build(IdentityProviderApi.class);
        try {
            // uncomment the below to set overrides at the request level
            // ScimStatusResponse result = apiInstance.getScim().execute(opts);

            ScimStatusResponse result = apiInstance.getScim().execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling IdentityProviderApi#getScim");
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

[**ScimStatusResponse**](../model/ScimStatusResponse.md)


### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The SCIM status |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## removeSamlConfiguration

> removeSamlConfiguration()

[EXPERIMENTAL] RemoveSamlConfiguration: Remove SAML configuration

Removes the SAML configuration and deletes its X509 certificate

### Example

```java
import com.finbourne.sdk.services.identity.model.*;
import com.finbourne.sdk.services.identity.api.IdentityProviderApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class IdentityProviderApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        IdentityProviderApi apiInstance = apiFactory.build(IdentityProviderApi.class);
        try {
            // uncomment the below to set overrides at the request level
            // apiInstance.removeSamlConfiguration().execute(opts);

            apiInstance.removeSamlConfiguration().execute();
        } catch (ApiException e) {
            System.err.println("Exception when calling IdentityProviderApi#removeSamlConfiguration");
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

null (empty response body)


### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | No Content |  -  |
| **404** | No SAML configuration exists for the domain |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## removeScim

> removeScim()

RemoveScim: Remove SCIM

Deactivates any existing SCIM API token

### Example

```java
import com.finbourne.sdk.services.identity.model.*;
import com.finbourne.sdk.services.identity.api.IdentityProviderApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class IdentityProviderApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        IdentityProviderApi apiInstance = apiFactory.build(IdentityProviderApi.class);
        try {
            // uncomment the below to set overrides at the request level
            // apiInstance.removeScim().execute(opts);

            apiInstance.removeScim().execute();
        } catch (ApiException e) {
            System.err.println("Exception when calling IdentityProviderApi#removeScim");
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

null (empty response body)


### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | No Content |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## startSamlConfiguration

> CustomerSsoLinks startSamlConfiguration()

[EXPERIMENTAL] StartSamlConfiguration: Start SAML configuration

Starts the SAML configuration with placeholder values, so that the details of LUSID as the service provider can be entered into the identity provider before its own values are known. The placeholder values are saved with a new certificate whose private key is discarded. If placeholder values are already saved, they are saved again with a new certificate, keeping the reply address, audience and role rule, and the previous certificate is deleted. A new configuration takes its roles from the fbn-groups SAML attribute until it is connected. Fails if the identity provider&#39;s own values are already saved. Returns only the details of LUSID to enter into the identity provider; the whole SAML configuration is returned by Get SAML configuration

### Example

```java
import com.finbourne.sdk.services.identity.model.*;
import com.finbourne.sdk.services.identity.api.IdentityProviderApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class IdentityProviderApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        IdentityProviderApi apiInstance = apiFactory.build(IdentityProviderApi.class);
        try {
            // uncomment the below to set overrides at the request level
            // CustomerSsoLinks result = apiInstance.startSamlConfiguration().execute(opts);

            CustomerSsoLinks result = apiInstance.startSamlConfiguration().execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling IdentityProviderApi#startSamlConfiguration");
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

[**CustomerSsoLinks**](../model/CustomerSsoLinks.md)


### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | The details of LUSID to enter into the identity provider |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)
