# com.finbourne.sdk.services.lusid.model.TaxClient
classname TaxClient
A client of the tax area: a life company, which is a Fund that holds member Funds in a fund structure and is  inside the UK chargeable gains regime.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**displayName** | **String** | The name of the client, which is that of the company&#39;s own Fund. | [default to String]
**memberFunds** | [**List&lt;ResourceId&gt;**](ResourceId.md) | The member Funds the company holds that the caller can read, ordered by scope and code. | [default to List<ResourceId>]

```java
import com.finbourne.sdk.services.lusid.model.TaxClient;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId id = new ResourceId();
String displayName = "example displayName";
List<ResourceId> memberFunds = new List<ResourceId>();


TaxClient taxClientInstance = new TaxClient()
    .id(id)
    .displayName(displayName)
    .memberFunds(memberFunds);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)