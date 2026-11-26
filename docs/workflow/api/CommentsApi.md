# CommentsApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createTaskComment**](CommentsApi.md#createTaskComment) | **POST** /workflow/api/tasks/{id}/comments | [EXPERIMENTAL] CreateTaskComment: Add a Comment to a Task |
| [**listTaskComments**](CommentsApi.md#listTaskComments) | **GET** /workflow/api/tasks/{id}/comments | [EXPERIMENTAL] ListTaskComments: List the Comments of a Task |



## createTaskComment

> TaskComment createTaskComment(id, createTaskCommentRequest)

[EXPERIMENTAL] CreateTaskComment: Add a Comment to a Task

Adding a Comment does not change the state of the Task, fire any of its triggers or run any of its             actions. The author of the Comment is the user making the request

### Example

```java
import com.finbourne.sdk.services.workflow.model.*;
import com.finbourne.sdk.services.workflow.api.CommentsApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class CommentsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        CommentsApi apiInstance = apiFactory.build(CommentsApi.class);
        String id = "id_example"; // String | The Id of the Task to add the Comment to
        CreateTaskCommentRequest createTaskCommentRequest = new CreateTaskCommentRequest(); // CreateTaskCommentRequest | The Comment to add
        try {
            // uncomment the below to set overrides at the request level
            // TaskComment result = apiInstance.createTaskComment(id, createTaskCommentRequest).execute(opts);

            TaskComment result = apiInstance.createTaskComment(id, createTaskCommentRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling CommentsApi#createTaskComment");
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
| **id** | **String**| The Id of the Task to add the Comment to | |
| **createTaskCommentRequest** | [**CreateTaskCommentRequest**](../model/CreateTaskCommentRequest.md)| The Comment to add | |

### Return type

[**TaskComment**](../model/TaskComment.md)


### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created |  -  |
| **400** | The details of the input related failure |  -  |
| **404** | Task not found. |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


## listTaskComments

> PagedResourceListOfTaskComment listTaskComments(id, asAt, filter, limit, page)

[EXPERIMENTAL] ListTaskComments: List the Comments of a Task

### Example

```java
import com.finbourne.sdk.services.workflow.model.*;
import com.finbourne.sdk.services.workflow.api.CommentsApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class CommentsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        CommentsApi apiInstance = apiFactory.build(CommentsApi.class);
        String id = "id_example"; // String | The Id of the Task that owns the Comments
        OffsetDateTime asAt = OffsetDateTime.now(); // OffsetDateTime | The asAt datetime at which to list the Comments and to find the Task that owns them. A Task             that has since been deleted still lists its Comments at an asAt from before it was deleted. Defaults to the             latest version of the Task and of each Comment if not specified.
        String filter = "filter_example"; // String | Expression to filter the result set. Read more about filtering results from LUSID here:             https://support.lusid.com/filtering-results-from-lusid.
        Integer limit = 10; // Integer | When paginating, limit the number of returned results to this many.
        String page = "page_example"; // String | The pagination token to use to continue listing Comments from a previous call to list             Comments. This value is returned from the previous call. If a pagination token is provided the filter and             asAt fields must not have changed since the original request.
        try {
            // uncomment the below to set overrides at the request level
            // PagedResourceListOfTaskComment result = apiInstance.listTaskComments(id, asAt, filter, limit, page).execute(opts);

            PagedResourceListOfTaskComment result = apiInstance.listTaskComments(id, asAt, filter, limit, page).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling CommentsApi#listTaskComments");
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
| **id** | **String**| The Id of the Task that owns the Comments | |
| **asAt** | **OffsetDateTime**| The asAt datetime at which to list the Comments and to find the Task that owns them. A Task             that has since been deleted still lists its Comments at an asAt from before it was deleted. Defaults to the             latest version of the Task and of each Comment if not specified. | [optional] |
| **filter** | **String**| Expression to filter the result set. Read more about filtering results from LUSID here:             https://support.lusid.com/filtering-results-from-lusid. | [optional] |
| **limit** | **Integer**| When paginating, limit the number of returned results to this many. | [optional] [default to 10] |
| **page** | **String**| The pagination token to use to continue listing Comments from a previous call to list             Comments. This value is returned from the previous call. If a pagination token is provided the filter and             asAt fields must not have changed since the original request. | [optional] |

### Return type

[**PagedResourceListOfTaskComment**](../model/PagedResourceListOfTaskComment.md)


### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | The details of the input related failure |  -  |
| **404** | Task not found. |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)
