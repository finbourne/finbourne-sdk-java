# com.finbourne.sdk.services.horizon.model.ReplayTransactionsRequest
classname ReplayTransactionsRequest
Request to replay one or more transactions through a TPF instance. The instance ID is specified in the route path.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transactions** | [**List&lt;ReplayTransactionItem&gt;**](ReplayTransactionItem.md) | The transactions to replay, each named by its portfolio. | [default to List<ReplayTransactionItem>]
**mode** | **String** | Replay mode - DryRun (preview only) or Committed (real send). A DryRun previews at most 50 transactions. | [default to String]

```java
import com.finbourne.sdk.services.horizon.model.ReplayTransactionsRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<ReplayTransactionItem> transactions = new List<ReplayTransactionItem>();
String mode = "example mode";


ReplayTransactionsRequest replayTransactionsRequestInstance = new ReplayTransactionsRequest()
    .transactions(transactions)
    .mode(mode);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)