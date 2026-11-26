# com.finbourne.sdk.services.lusid.model.A2BCorrectionCause
classname A2BCorrectionCause
A transaction behind a BackdatedCorrection movement, with the journal action that put it there

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transactionId** | **String** | The unique identifier of the transaction behind the correction. | [optional] [default to String]
**action** | **String** | How the late change reached the ledger: TrueUp for a transaction that was booked, Reversal for one that was cancelled, ReversalAndTrueUp for one that was amended. Available values: TrueUp, Reversal, ReversalAndTrueUp. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.A2BCorrectionCause;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String transactionId = "example transactionId";
@javax.annotation.Nullable String action = "example action";


A2BCorrectionCause a2BCorrectionCauseInstance = new A2BCorrectionCause()
    .transactionId(transactionId)
    .action(action);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)