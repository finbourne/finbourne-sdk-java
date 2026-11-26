# com.finbourne.sdk.services.horizon.model.ReplayTransactionsResponse
classname ReplayTransactionsResponse
Response from a replay transactions operation. For DryRun, `PayloadOutput` carries the preview payload in the instance's configured output format (CSV or XML) and `Outcomes` holds one entry per requested item; for Committed both are empty.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**batchReferenceId** | **String** |  | [default to String]
**mode** | **String** |  | [default to String]
**transactionCount** | **Integer** |  | [default to Integer]
**payloadOutput** | **String** |  | [default to String]
**message** | **String** |  | [default to String]
**outcomes** | [**List&lt;ReplayTransactionOutcome&gt;**](ReplayTransactionOutcome.md) |  | [optional] [default to List<ReplayTransactionOutcome>]

```java
import com.finbourne.sdk.services.horizon.model.ReplayTransactionsResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

String batchReferenceId = "example batchReferenceId";
String mode = "example mode";
Integer transactionCount = new Integer("100.00");
String payloadOutput = "example payloadOutput";
String message = "example message";
@javax.annotation.Nullable List<ReplayTransactionOutcome> outcomes = new List<ReplayTransactionOutcome>();


ReplayTransactionsResponse replayTransactionsResponseInstance = new ReplayTransactionsResponse()
    .batchReferenceId(batchReferenceId)
    .mode(mode)
    .transactionCount(transactionCount)
    .payloadOutput(payloadOutput)
    .message(message)
    .outcomes(outcomes);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)