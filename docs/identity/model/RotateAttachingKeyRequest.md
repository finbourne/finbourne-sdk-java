# com.finbourne.sdk.services.identity.model.RotateAttachingKeyRequest
classname RotateAttachingKeyRequest
Request body for replacing the Attaching Key on a cell that is already Attached to a parent admin domain. The parent admin domain is unchanged.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pat** | **String** | The new Attaching Key issued by the parent admin portal. | [default to String]

```java
import com.finbourne.sdk.services.identity.model.RotateAttachingKeyRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String pat = "example pat";


RotateAttachingKeyRequest rotateAttachingKeyRequestInstance = new RotateAttachingKeyRequest()
    .pat(pat);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)