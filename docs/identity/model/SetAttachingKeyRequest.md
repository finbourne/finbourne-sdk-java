# com.finbourne.sdk.services.identity.model.SetAttachingKeyRequest
classname SetAttachingKeyRequest
Request body for setting the Attaching Key on a child cell. Together the values identify the parent admin domain, this cell as the parent knows it, and the key used to authenticate the attachment.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pat** | **String** | The Attaching Key issued by the parent admin portal when the cell was registered there. | [default to String]
**parentDomainName** | **String** | The parent admin domain that issued the Attaching Key. Once set, the parent admin domain cannot be changed by later calls. | [default to String]
**parentAssignedCellId** | **Long** | The identifier the parent admin portal assigned to this cell, shown alongside the Attaching Key. | [optional] [default to Long]

```java
import com.finbourne.sdk.services.identity.model.SetAttachingKeyRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String pat = "example pat";
String parentDomainName = "example parentDomainName";
Long parentAssignedCellId = new Long("100.00");


SetAttachingKeyRequest setAttachingKeyRequestInstance = new SetAttachingKeyRequest()
    .pat(pat)
    .parentDomainName(parentDomainName)
    .parentAssignedCellId(parentAssignedCellId);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)