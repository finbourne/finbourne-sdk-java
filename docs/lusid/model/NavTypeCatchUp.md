# com.finbourne.sdk.services.lusid.model.NavTypeCatchUp
classname NavTypeCatchUp
The number of valuation points the leader finalised while a follower NAV type was dormant (deactivated).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**navTypeCode** | **String** | The code of the follower NAV type that was reactivated. | [default to String]
**catchUpCount** | **Integer** | The number of valuation points the leader finalised while this follower NAV type was dormant (deactivated). | [default to Integer]

```java
import com.finbourne.sdk.services.lusid.model.NavTypeCatchUp;
import java.util.*;
import java.lang.System;
import java.net.URI;

String navTypeCode = "example navTypeCode";
Integer catchUpCount = new Integer("100.00");


NavTypeCatchUp navTypeCatchUpInstance = new NavTypeCatchUp()
    .navTypeCode(navTypeCode)
    .catchUpCount(catchUpCount);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)