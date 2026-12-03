# com.finbourne.sdk.services.horizon.model.TpfTransactionSearchResponse
classname TpfTransactionSearchResponse
TPF send history record

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transactionId** | **String** | Transaction identifier | [default to String]
**instanceId** | [**UUID**](UUID.md) | Integration instance ID where the transaction was processed | [default to UUID]
**instanceName** | **String** | Integration instance name | [default to String]
**batchId** | [**UUID**](UUID.md) | Unique identifier of the batch | [default to UUID]
**runId** | [**UUID**](UUID.md) | The run that processed the transaction for this instance, as shown in run monitoring | [default to UUID]
**runStartTime** | [**OffsetDateTime**](OffsetDateTime.md) | Timestamp when the batch/run started | [default to OffsetDateTime]
**publicationStatus** | **String** | Outcome of the transaction&#39;s build (Sent | Skipped | Failed) | [default to String]
**outcome** | **String** | The same value as PublicationStatus under the name the screens use; PublicationStatus stays for existing clients. | [default to String]
**eventType** | **String** | The TPF event type that triggered this publication (New, Amended, Cancelled, NothingToDo, InstrumentMatured, InstrumentPartialClosure, InstrumentFullClosure, InstrumentInterestPayment, LastSentPropertyUpdated). Null for rows persisted before it was recorded, for transactions skipped as excluded, and for rows written before the build computed it (for example a transaction not found in LUSID). Never Queued: the search returns built rows only. Distinct from PublicationStatus, which says what happened to the row. | [optional] [default to String]
**instrumentName** | **String** | Instrument name | [default to String]
**instrumentType** | **String** | Instrument type | [default to String]
**tradeDate** | [**OffsetDateTime**](OffsetDateTime.md) | Trade date and time of the transaction, which From and To match on; for an instrument event, that of the transaction it belongs to. A generated term deposit leg (interest or principal) is a transaction of its own and carries the leg&#39;s own date, which for the principal leg is the maturity day. Null when the run read no transaction. Rows recorded before this release hold, as midnight UTC, the day the run then stored, which was mostly when LUSID recorded the transaction or, for a maturity, its maturity date | [optional] [default to OffsetDateTime]
**settlementDate** | [**OffsetDateTime**](OffsetDateTime.md) | Settlement date and time of the transaction; null when it has none or the run read no transaction. Rows recorded before this release hold midnight UTC of the day stored | [optional] [default to OffsetDateTime]
**skipReason** | **String** | Reason the transaction was skipped (if applicable) | [optional] [default to String]
**fileName** | **String** | Output file associated with the publication run | [optional] [default to String]
**destinations** | **List&lt;String&gt;** | Destinations to which the transaction was published | [optional] [default to List<String>]
**portfolioCode** | **String** | PortfolioCode showing portfolio code | [optional] [default to String]
**portfolioScope** | **String** | PortfolioScope displaying portfolio scope | [optional] [default to String]
**failureReason** | **String** | FailureReason to show failure reason | [optional] [default to String]
**failureStage** | **String** | Stage at which a failed transaction failed: Build or Delivery | [optional] [default to String]
**sentAt** | [**OffsetDateTime**](OffsetDateTime.md) | When the transaction was sent, which is when its file reached a destination. Empty for Skipped and Failed rows | [optional] [default to OffsetDateTime]
**instrumentId** | **String** | InstrumentId showing instrument id of transaction | [optional] [default to String]
**instrumentScope** | **String** | The scope the build resolved the instrument in; null for rows built before it was recorded | [optional] [default to String]
**latestEntryTime** | [**OffsetDateTime**](OffsetDateTime.md) | When LUSID recorded the version of the transaction the run read (its cancel time once cancelled), rounded up to the microsecond to use as an As At; a generated leg carries its own, or its placement&#39;s cancel time. Not to be compared for equality with LUSID&#39;s entryDateTime. Null when the run read no transaction, and for older rows | [optional] [default to OffsetDateTime]
**isLatestForReplay** | **Boolean** | True for the one row the replay endpoint judges this transaction on: the newest row for the transaction ID in the row&#39;s own portfolio scope and code on this instance, passing over a Skipped row written because a replay could not replay the transaction. The row&#39;s own portfolio is the one recorded on the row, not the portfolio shown from the batched transaction, so a row with no portfolio of its own is never marked. It is worked out over all of the instance&#39;s rows, whatever the date range, status, filter, sort or page, so at most one row per transaction, portfolio and instance is marked, and none when every row is such a Skipped row. Not filterable or sortable. Unrelated to latestEntryTime | [default to Boolean]

```java
import com.finbourne.sdk.services.horizon.model.TpfTransactionSearchResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

String transactionId = "example transactionId";
UUID instanceId = "example instanceId";
String instanceName = "example instanceName";
UUID batchId = "example batchId";
UUID runId = "example runId";
OffsetDateTime runStartTime = OffsetDateTime.now();
String publicationStatus = "example publicationStatus";
String outcome = "example outcome";
@javax.annotation.Nullable String eventType = "example eventType";
String instrumentName = "example instrumentName";
String instrumentType = "example instrumentType";
@javax.annotation.Nullable OffsetDateTime tradeDate = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime settlementDate = OffsetDateTime.now();
@javax.annotation.Nullable String skipReason = "example skipReason";
@javax.annotation.Nullable String fileName = "example fileName";
@javax.annotation.Nullable List<String> destinations = new List<String>();
@javax.annotation.Nullable String portfolioCode = "example portfolioCode";
@javax.annotation.Nullable String portfolioScope = "example portfolioScope";
@javax.annotation.Nullable String failureReason = "example failureReason";
@javax.annotation.Nullable String failureStage = "example failureStage";
@javax.annotation.Nullable OffsetDateTime sentAt = OffsetDateTime.now();
@javax.annotation.Nullable String instrumentId = "example instrumentId";
@javax.annotation.Nullable String instrumentScope = "example instrumentScope";
@javax.annotation.Nullable OffsetDateTime latestEntryTime = OffsetDateTime.now();
Boolean isLatestForReplay = true;


TpfTransactionSearchResponse tpfTransactionSearchResponseInstance = new TpfTransactionSearchResponse()
    .transactionId(transactionId)
    .instanceId(instanceId)
    .instanceName(instanceName)
    .batchId(batchId)
    .runId(runId)
    .runStartTime(runStartTime)
    .publicationStatus(publicationStatus)
    .outcome(outcome)
    .eventType(eventType)
    .instrumentName(instrumentName)
    .instrumentType(instrumentType)
    .tradeDate(tradeDate)
    .settlementDate(settlementDate)
    .skipReason(skipReason)
    .fileName(fileName)
    .destinations(destinations)
    .portfolioCode(portfolioCode)
    .portfolioScope(portfolioScope)
    .failureReason(failureReason)
    .failureStage(failureStage)
    .sentAt(sentAt)
    .instrumentId(instrumentId)
    .instrumentScope(instrumentScope)
    .latestEntryTime(latestEntryTime)
    .isLatestForReplay(isLatestForReplay);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)