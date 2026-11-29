# com.finbourne.sdk.services.lusid.model.StringMapPair
classname StringMapPair

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sourceValue** | **String** | The value to map from. Must be unique within the list (case-sensitive). May be an empty string. | [default to String]
**targetValue** | **String** | The value the sourceValue maps to. May be an empty string. | [default to String]

```java
import com.finbourne.sdk.services.lusid.model.StringMapPair;
import java.util.*;
import java.lang.System;
import java.net.URI;

String sourceValue = "example sourceValue";
String targetValue = "example targetValue";


StringMapPair stringMapPairInstance = new StringMapPair()
    .sourceValue(sourceValue)
    .targetValue(targetValue);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)