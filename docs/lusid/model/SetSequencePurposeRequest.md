# com.finbourne.sdk.services.lusid.model.SetSequencePurposeRequest
classname SetSequencePurposeRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**purpose** | **String** | What the values of the sequence are intended to be used for. Replaces any purpose the sequence already has. Leave out or set to null to clear the purpose. Available values: TransactionId, SettlementInstructionId, OrderId, BlockId, PlacementId, ExecutionId, AllocationId, PaymentInstructionId, PaymentRecordId. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.SetSequencePurposeRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String purpose = "example purpose";


SetSequencePurposeRequest setSequencePurposeRequestInstance = new SetSequencePurposeRequest()
    .purpose(purpose);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)