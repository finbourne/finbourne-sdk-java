# com.finbourne.sdk.services.lusid.model.PackTypeContract
classname PackTypeContract
The register deltas a transaction type must carry for the partner register to read right.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **String** | The transaction type the contract is for. | [default to String]
**requiredDeltas** | [**List&lt;PackRegisterDelta&gt;**](PackRegisterDelta.md) | The register balance deltas the type must carry, counted with repeats. | [default to List<PackRegisterDelta>]
**optionalDeltas** | [**List&lt;PackRegisterDelta&gt;**](PackRegisterDelta.md) | The register balance deltas the type may carry, each at most once, in the direction given and from the source given. | [default to List<PackRegisterDelta>]

```java
import com.finbourne.sdk.services.lusid.model.PackTypeContract;
import java.util.*;
import java.lang.System;
import java.net.URI;

String type = "example type";
List<PackRegisterDelta> requiredDeltas = new List<PackRegisterDelta>();
List<PackRegisterDelta> optionalDeltas = new List<PackRegisterDelta>();


PackTypeContract packTypeContractInstance = new PackTypeContract()
    .type(type)
    .requiredDeltas(requiredDeltas)
    .optionalDeltas(optionalDeltas);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)