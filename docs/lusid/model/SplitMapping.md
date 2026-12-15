# com.finbourne.sdk.services.lusid.model.SplitMapping
classname SplitMapping

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transactionClasses** | **List&lt;String&gt;** |  | [default to List<String>]
**bucketSet** | **String** |  | [default to String]
**components** | **Map&lt;String, String&gt;** |  | [default to Map<String, String>]
**totalRateRounding** | [**SplitRateRounding**](SplitRateRounding.md) |  | [optional] [default to SplitRateRounding]
**postDilutionToFund** | **Boolean** |  | [optional] [default to Boolean]
**variants** | **Map&lt;String, String&gt;** |  | [optional] [default to Map<String, String>]
**postRoundingToFund** | **Boolean** |  | [optional] [default to Boolean]

```java
import com.finbourne.sdk.services.lusid.model.SplitMapping;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<String> transactionClasses = new List<String>();
String bucketSet = "example bucketSet";
Map<String, String> components = new Map<String, String>();
SplitRateRounding totalRateRounding = new SplitRateRounding();
@javax.annotation.Nullable Boolean postDilutionToFund = true;
@javax.annotation.Nullable Map<String, String> variants = new Map<String, String>();
@javax.annotation.Nullable Boolean postRoundingToFund = true;


SplitMapping splitMappingInstance = new SplitMapping()
    .transactionClasses(transactionClasses)
    .bucketSet(bucketSet)
    .components(components)
    .totalRateRounding(totalRateRounding)
    .postDilutionToFund(postDilutionToFund)
    .variants(variants)
    .postRoundingToFund(postRoundingToFund);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)