# com.finbourne.sdk.services.lusid.model.ExpressionError
classname ExpressionError
A problem with an expression, with where in the expression it arose.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** | The name of the error, as a LUSID error response for the same failure would give it. | [optional] [default to String]
**code** | **Integer** | The LUSID error code, as a LUSID error response for the same failure would give it. | [optional] [default to Integer]
**title** | **String** | A short description of the problem. | [optional] [default to String]
**detail** | **String** | A full description of the problem. | [optional] [default to String]
**errorDetails** | [**List&lt;Map&lt;String, String&gt;&gt;**](Map.md) | Any additional information about the problem. A problem with a particular request field gives the field under &#39;field&#39; and the message under &#39;message&#39;. | [optional] [default to List<Map<String, String>>]
**start** | **Integer** | The zero-based offset, in UTF-16 code units, of the start of the part of the expression the problem arose in. Null when the problem has no location in the expression, for example when the whole expression resolves to the wrong value type. | [optional] [default to Integer]
**length** | **Integer** | The length, in UTF-16 code units, of the part of the expression the problem arose in. Zero where the expression ends before something it needs. Null exactly when start is null. | [optional] [default to Integer]

```java
import com.finbourne.sdk.services.lusid.model.ExpressionError;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String name = "example name";
Integer code = new Integer("100.00");
@javax.annotation.Nullable String title = "example title";
@javax.annotation.Nullable String detail = "example detail";
@javax.annotation.Nullable List<Map<String, String>> errorDetails = new List<Map<String, String>>();
@javax.annotation.Nullable Integer start = new Integer("100.00");
@javax.annotation.Nullable Integer length = new Integer("100.00");


ExpressionError expressionErrorInstance = new ExpressionError()
    .name(name)
    .code(code)
    .title(title)
    .detail(detail)
    .errorDetails(errorDetails)
    .start(start)
    .length(length);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)