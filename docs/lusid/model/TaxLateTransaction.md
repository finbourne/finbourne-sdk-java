# com.finbourne.sdk.services.lusid.model.TaxLateTransaction
classname TaxLateTransaction

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolio** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**transactionId** | **String** | The identifier of the transaction. | [default to String]
**changeType** | **String** | What was done to the transaction. Available values: TransactionAdded, TransactionAmended, TransactionCancelled. | [default to String]
**instrumentId** | **String** | The LUSID unique identifier of the transaction&#39;s instrument. | [default to String]
**instrumentName** | **String** | The name of the transaction&#39;s instrument. | [optional] [default to String]
**transactionType** | **String** | The type of the transaction. | [default to String]
**tradeDate** | [**OffsetDateTime**](OffsetDateTime.md) | The trade date of the transaction. | [default to OffsetDateTime]
**settlementDate** | [**OffsetDateTime**](OffsetDateTime.md) | The settlement date of the transaction. | [default to OffsetDateTime]
**enteredAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt the change was made at. Absent where the records do not carry it. | [optional] [default to OffsetDateTime]
**userId** | **String** | The user who made the change. Absent where the records do not carry it. | [optional] [default to String]
**inPeriod** | **Boolean** | Whether the trade date is inside the tax period. A transaction dated before the period is listed as well, because it changes what the period opens with. | [default to Boolean]

```java
import com.finbourne.sdk.services.lusid.model.TaxLateTransaction;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId portfolio = new ResourceId();
String transactionId = "example transactionId";
String changeType = "example changeType";
String instrumentId = "example instrumentId";
@javax.annotation.Nullable String instrumentName = "example instrumentName";
String transactionType = "example transactionType";
OffsetDateTime tradeDate = OffsetDateTime.now();
OffsetDateTime settlementDate = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime enteredAt = OffsetDateTime.now();
@javax.annotation.Nullable String userId = "example userId";
Boolean inPeriod = true;


TaxLateTransaction taxLateTransactionInstance = new TaxLateTransaction()
    .portfolio(portfolio)
    .transactionId(transactionId)
    .changeType(changeType)
    .instrumentId(instrumentId)
    .instrumentName(instrumentName)
    .transactionType(transactionType)
    .tradeDate(tradeDate)
    .settlementDate(settlementDate)
    .enteredAt(enteredAt)
    .userId(userId)
    .inPeriod(inPeriod);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)