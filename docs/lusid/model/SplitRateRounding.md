# com.finbourne.sdk.services.lusid.model.SplitRateRounding
classname SplitRateRounding

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**precision** | **Integer** |  | [default to Integer]
**roundingType** | **String** | Available values: None, Down, Up, Nearest. | [default to String]

```java
import com.finbourne.sdk.services.lusid.model.SplitRateRounding;
import java.util.*;
import java.lang.System;
import java.net.URI;

Integer precision = new Integer("100.00");
String roundingType = "example roundingType";


SplitRateRounding splitRateRoundingInstance = new SplitRateRounding()
    .precision(precision)
    .roundingType(roundingType);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)