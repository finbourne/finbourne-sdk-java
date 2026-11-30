# com.finbourne.sdk.services.horizon.model.TransactionResponse
classname TransactionResponse
Response containing details of a single transaction for a run. A transaction built twice in one batch appears once per build. FailureStage says whether a failed transaction failed while being built (Build) or while its file was being delivered (Delivery).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transactionId** | **String** |  | [default to String]
**publicationStatus** | **String** | The outcome the screens show for this row: Sent, Skipped or Failed, or the element status for an element not yet built. | [default to String]
**portfolioScope** | **String** |  | [optional] [default to String]
**portfolioCode** | **String** |  | [optional] [default to String]
**instrumentId** | **String** |  | [optional] [default to String]
**instrumentType** | **String** |  | [optional] [default to String]
**instrumentName** | **String** |  | [optional] [default to String]
**tradeDate** | [**OffsetDateTime**](OffsetDateTime.md) | Trade date and time of the transaction, in UTC; for an instrument event, that of the transaction it belongs to. A generated term deposit leg (interest or principal) is a transaction of its own and carries the leg&#39;s own date, which for the principal leg is the maturity day. Null when the run read no transaction or the element was not built. Rows recorded before this release hold midnight UTC of the day the run then stored. | [optional] [default to OffsetDateTime]
**settlementDate** | [**OffsetDateTime**](OffsetDateTime.md) | Settlement date and time of the transaction, in UTC; null when it has none, the run read no transaction or the element was not built. Rows recorded before this release hold midnight UTC of the day stored. | [optional] [default to OffsetDateTime]
**status** | **String** | The batch element&#39;s processing state as the worker left it, not the outcome; read PublicationStatus for that. | [default to String]
**skipReason** | **String** |  | [optional] [default to String]
**failureReason** | **String** |  | [optional] [default to String]
**outputFileName** | **String** |  | [optional] [default to String]
**sentAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**destinations** | [**List&lt;DestinationResponse&gt;**](DestinationResponse.md) |  | [default to List<DestinationResponse>]
**failureStage** | **String** |  | [optional] [default to String]
**instrumentScope** | **String** | The scope the build resolved the instrument in; null for rows built before it was recorded. | [optional] [default to String]
**outcome** | **String** | The same value as PublicationStatus under the name the screens use; PublicationStatus stays for existing clients. | [default to String]
**eventType** | **String** | The TPF event type that triggered this publication (New, Amended, Cancelled, ...); Queued for an element not yet built; null otherwise. | [optional] [default to String]
**latestEntryTime** | [**OffsetDateTime**](OffsetDateTime.md) | When LUSID recorded the version of the transaction the run read (its cancel time once cancelled), rounded up to the microsecond to use as an As At; a generated leg carries its own, or its placement&#39;s cancel time. Not to be compared for equality with LUSID&#39;s entryDateTime. Null when the run read no transaction, for an element not built yet, and for older rows. | [optional] [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.horizon.model.TransactionResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

String transactionId = "example transactionId";
String publicationStatus = "example publicationStatus";
@javax.annotation.Nullable String portfolioScope = "example portfolioScope";
@javax.annotation.Nullable String portfolioCode = "example portfolioCode";
@javax.annotation.Nullable String instrumentId = "example instrumentId";
@javax.annotation.Nullable String instrumentType = "example instrumentType";
@javax.annotation.Nullable String instrumentName = "example instrumentName";
@javax.annotation.Nullable OffsetDateTime tradeDate = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime settlementDate = OffsetDateTime.now();
String status = "example status";
@javax.annotation.Nullable String skipReason = "example skipReason";
@javax.annotation.Nullable String failureReason = "example failureReason";
@javax.annotation.Nullable String outputFileName = "example outputFileName";
@javax.annotation.Nullable OffsetDateTime sentAt = OffsetDateTime.now();
List<DestinationResponse> destinations = new List<DestinationResponse>();
@javax.annotation.Nullable String failureStage = "example failureStage";
@javax.annotation.Nullable String instrumentScope = "example instrumentScope";
String outcome = "example outcome";
@javax.annotation.Nullable String eventType = "example eventType";
@javax.annotation.Nullable OffsetDateTime latestEntryTime = OffsetDateTime.now();


TransactionResponse transactionResponseInstance = new TransactionResponse()
    .transactionId(transactionId)
    .publicationStatus(publicationStatus)
    .portfolioScope(portfolioScope)
    .portfolioCode(portfolioCode)
    .instrumentId(instrumentId)
    .instrumentType(instrumentType)
    .instrumentName(instrumentName)
    .tradeDate(tradeDate)
    .settlementDate(settlementDate)
    .status(status)
    .skipReason(skipReason)
    .failureReason(failureReason)
    .outputFileName(outputFileName)
    .sentAt(sentAt)
    .destinations(destinations)
    .failureStage(failureStage)
    .instrumentScope(instrumentScope)
    .outcome(outcome)
    .eventType(eventType)
    .latestEntryTime(latestEntryTime);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)