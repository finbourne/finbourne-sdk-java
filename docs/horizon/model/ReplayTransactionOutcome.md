# com.finbourne.sdk.services.horizon.model.ReplayTransactionOutcome
classname ReplayTransactionOutcome
What a DryRun preview found for one requested item. `Outcome` is Sent, Skipped or Failed, and `Reason` is set for Skipped and Failed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolioScope** | **String** |  | [default to String]
**portfolioCode** | **String** |  | [default to String]
**transactionId** | **String** |  | [default to String]
**outcome** | **String** |  | [default to String]
**reason** | **String** |  | [optional] [default to String]

```java
import com.finbourne.sdk.services.horizon.model.ReplayTransactionOutcome;
import java.util.*;
import java.lang.System;
import java.net.URI;

String portfolioScope = "example portfolioScope";
String portfolioCode = "example portfolioCode";
String transactionId = "example transactionId";
String outcome = "example outcome";
@javax.annotation.Nullable String reason = "example reason";


ReplayTransactionOutcome replayTransactionOutcomeInstance = new ReplayTransactionOutcome()
    .portfolioScope(portfolioScope)
    .portfolioCode(portfolioCode)
    .transactionId(transactionId)
    .outcome(outcome)
    .reason(reason);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)