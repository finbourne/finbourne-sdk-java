# com.finbourne.sdk.services.lusid.model.QuoteMetadataFilter
classname QuoteMetadataFilter
Restricts a market data rule to quotes whose metadata field holds a required value.  The rule reads the latest quote in its quote interval as usual. When that quote does not pass the filter,  the rule has found no quote and the next rule is tried.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**field** | **String** | The name of a metadata field declared in the Quote market data field configuration.  The name is matched exactly, including case. | [default to String]
**operator** | **String** | How the quote&#39;s value for the field is compared: &#39;eq&#39; requires it to equal Value, and &#39;in&#39; requires it  to equal one of Values. A quote with no value for the field does not match. | [default to String]
**value** | **String** | The required value when Operator is &#39;eq&#39;. Compared exactly, including case. Not given when Operator is &#39;in&#39;. | [optional] [default to String]
**values** | **List&lt;String&gt;** | The accepted values when Operator is &#39;in&#39;, at most 20. Compared exactly, including case. Not given when Operator is &#39;eq&#39;. | [optional] [default to List<String>]

```java
import com.finbourne.sdk.services.lusid.model.QuoteMetadataFilter;
import java.util.*;
import java.lang.System;
import java.net.URI;

String field = "example field";
String operator = "example operator";
@javax.annotation.Nullable String value = "example value";
@javax.annotation.Nullable List<String> values = new List<String>();


QuoteMetadataFilter quoteMetadataFilterInstance = new QuoteMetadataFilter()
    .field(field)
    .operator(operator)
    .value(value)
    .values(values);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)