# com.finbourne.sdk.services.lusid.model.AdditionalRecipeFailure
classname AdditionalRecipeFailure
Why an additional recipe failed while running, with the values the error response of a separate  valuation under that recipe carries.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** | The name of the failure, for example &#39;MarketResolverFailure&#39;. | [optional] [default to String]
**code** | **Integer** | The LUSID error code of the failure. | [optional] [default to Integer]
**httpStatus** | **Integer** | The HTTP status a separate valuation under this recipe returns for the failure. | [optional] [default to Integer]
**title** | **String** | A short description of the failure. | [optional] [default to String]
**detail** | **String** | A longer description of the failure. | [optional] [default to String]
**errorDetails** | [**List&lt;Map&lt;String, String&gt;&gt;**](Map.md) | The items of the failure, each with an &#39;id&#39; and a &#39;detail&#39;. | [optional] [default to List<Map<String, String>>]

```java
import com.finbourne.sdk.services.lusid.model.AdditionalRecipeFailure;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String name = "example name";
Integer code = new Integer("100.00");
Integer httpStatus = new Integer("100.00");
@javax.annotation.Nullable String title = "example title";
@javax.annotation.Nullable String detail = "example detail";
@javax.annotation.Nullable List<Map<String, String>> errorDetails = new List<Map<String, String>>();


AdditionalRecipeFailure additionalRecipeFailureInstance = new AdditionalRecipeFailure()
    .name(name)
    .code(code)
    .httpStatus(httpStatus)
    .title(title)
    .detail(detail)
    .errorDetails(errorDetails);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)