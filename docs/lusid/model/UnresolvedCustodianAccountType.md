# com.finbourne.sdk.services.lusid.model.UnresolvedCustodianAccountType
classname UnresolvedCustodianAccountType

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accountType** | **String** |  | [default to String]
**accountSelector** | **String** | Available values: From, To. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.UnresolvedCustodianAccountType;
import java.util.*;
import java.lang.System;
import java.net.URI;

String accountType = "example accountType";
@javax.annotation.Nullable String accountSelector = "example accountSelector";


UnresolvedCustodianAccountType unresolvedCustodianAccountTypeInstance = new UnresolvedCustodianAccountType()
    .accountType(accountType)
    .accountSelector(accountSelector);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)