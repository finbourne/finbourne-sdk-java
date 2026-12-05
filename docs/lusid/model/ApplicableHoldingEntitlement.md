# com.finbourne.sdk.services.lusid.model.ApplicableHoldingEntitlement
classname ApplicableHoldingEntitlement
What a holding entitlement booked in a portfolio, or why it booked nothing.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**holdingEntitlementId** | **String** |  | [default to String]
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**holdingEntitlementPortfolioId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**holdingId** | **Long** |  | [default to Long]
**instrumentScope** | **String** |  | [default to String]
**lusidInstrumentId** | **String** |  | [default to String]
**exDate** | [**OffsetDateTime**](OffsetDateTime.md) |  | [default to OffsetDateTime]
**status** | **String** |  | [default to String]
**transactions** | [**List&lt;Transaction&gt;**](Transaction.md) |  | [optional] [default to List<Transaction>]
**diagnostics** | [**List&lt;TransactionDiagnostics&gt;**](TransactionDiagnostics.md) |  | [optional] [default to List<TransactionDiagnostics>]

```java
import com.finbourne.sdk.services.lusid.model.ApplicableHoldingEntitlement;
import java.util.*;
import java.lang.System;
import java.net.URI;

String holdingEntitlementId = "example holdingEntitlementId";
ResourceId portfolioId = new ResourceId();
ResourceId holdingEntitlementPortfolioId = new ResourceId();
Long holdingId = new Long("100.00");
String instrumentScope = "example instrumentScope";
String lusidInstrumentId = "example lusidInstrumentId";
OffsetDateTime exDate = OffsetDateTime.now();
String status = "example status";
@javax.annotation.Nullable List<Transaction> transactions = new List<Transaction>();
@javax.annotation.Nullable List<TransactionDiagnostics> diagnostics = new List<TransactionDiagnostics>();


ApplicableHoldingEntitlement applicableHoldingEntitlementInstance = new ApplicableHoldingEntitlement()
    .holdingEntitlementId(holdingEntitlementId)
    .portfolioId(portfolioId)
    .holdingEntitlementPortfolioId(holdingEntitlementPortfolioId)
    .holdingId(holdingId)
    .instrumentScope(instrumentScope)
    .lusidInstrumentId(lusidInstrumentId)
    .exDate(exDate)
    .status(status)
    .transactions(transactions)
    .diagnostics(diagnostics);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)