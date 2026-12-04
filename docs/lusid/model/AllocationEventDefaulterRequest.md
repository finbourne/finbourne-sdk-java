# com.finbourne.sdk.services.lusid.model.AllocationEventDefaulterRequest
classname AllocationEventDefaulterRequest
One line that defaulted on the call a Default names, as a request names it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**commitmentLineId** | **String** | The commitment line that defaulted. It must have been called on the defaulted call, have something outstanding on it, and not be defaulted on it already. | [default to String]
**amount** | **java.math.BigDecimal** | The amount the line defaulted on, in the call currency: above zero and at most what the line still owes on the call. Absent means its whole outstanding. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.AllocationEventDefaulterRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String commitmentLineId = "example commitmentLineId";
@javax.annotation.Nullable java.math.BigDecimal amount = new java.math.BigDecimal("100.00");


AllocationEventDefaulterRequest allocationEventDefaulterRequestInstance = new AllocationEventDefaulterRequest()
    .commitmentLineId(commitmentLineId)
    .amount(amount);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)