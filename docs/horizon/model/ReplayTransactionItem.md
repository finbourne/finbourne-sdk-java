# com.finbourne.sdk.services.horizon.model.ReplayTransactionItem
classname ReplayTransactionItem
One transaction to replay, named by the portfolio it belongs to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolioScope** | **String** | Scope of the portfolio the transaction belongs to. | [default to String]
**portfolioCode** | **String** | Code of the portfolio the transaction belongs to. | [default to String]
**transactionId** | **String** | The LUSID transaction ID. | [default to String]
**sendAsNew** | **Boolean** | Publish the transaction as New even when it is identical to the last row sent. Omitted means false. | [optional] [default to Boolean]

```java
import com.finbourne.sdk.services.horizon.model.ReplayTransactionItem;
import java.util.*;
import java.lang.System;
import java.net.URI;

String portfolioScope = "example portfolioScope";
String portfolioCode = "example portfolioCode";
String transactionId = "example transactionId";
@javax.annotation.Nullable Boolean sendAsNew = true;


ReplayTransactionItem replayTransactionItemInstance = new ReplayTransactionItem()
    .portfolioScope(portfolioScope)
    .portfolioCode(portfolioCode)
    .transactionId(transactionId)
    .sendAsNew(sendAsNew);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)