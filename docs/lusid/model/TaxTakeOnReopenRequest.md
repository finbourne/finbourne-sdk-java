# com.finbourne.sdk.services.lusid.model.TaxTakeOnReopenRequest
classname TaxTakeOnReopenRequest
A request to reopen a signed-off chargeable gains take-on.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reason** | **String** | The reason for reopening the take-on. It is kept on the take-on&#39;s history. | [default to String]

```java
import com.finbourne.sdk.services.lusid.model.TaxTakeOnReopenRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String reason = "example reason";


TaxTakeOnReopenRequest taxTakeOnReopenRequestInstance = new TaxTakeOnReopenRequest()
    .reason(reason);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)