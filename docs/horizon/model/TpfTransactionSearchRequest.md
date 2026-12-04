# com.finbourne.sdk.services.horizon.model.TpfTransactionSearchRequest
classname TpfTransactionSearchRequest
Request body for the POST transaction-search endpoint. Multiple values in TransactionIds and InstrumentIdentifiers are OR'd within each filter; both filters together are AND'd.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transactionIds** | **List&lt;String&gt;** | One or more LUSID transaction IDs to search for (max 50, each 1 to 256 characters). Values are OR&#39;d. An empty ID, or one with leading or trailing whitespace, is rejected with 400, as LUSID never stores one. | [optional] [default to List<String>]
**instrumentIdentifiers** | **List&lt;String&gt;** | One or more instrument identifiers to search for (max 50). Values are OR&#39;d. Accepts LusidInstrumentId, Isin, Figi, Ticker, Cusip, Sedol or ClientInternal values. Every value is matched exactly against the stored instrument id; non-LUID values are also resolved against LUSID instruments in the default scope, whose own matching rules (including case) apply. | [optional] [default to List<String>]
**instanceId** | **String** | Instance ID to filter by. Omit or leave null to search all instances the caller has access to. | [optional] [default to String]
**from** | [**OffsetDateTime**](OffsetDateTime.md) | First day of the range, inclusive. From and To are calendar days in the offset each is sent with, time of day ignored: send the user&#39;s offset (e.g. 2026-10-26T00:00:00-04:00) for their days, or Z for UTC days. A row is in range when its tradeDate is between From&#39;s 00:00 and the end of To&#39;s day, so a row with no tradeDate never is. A row recorded before tradeDate kept its time of day carries midnight UTC, so it can fall on the previous day west of UTC. A search by transactionIds or instrumentIdentifiers may omit either bound or both, and an omitted bound is open: only From returns rows from From onwards, only To rows up to To, and neither every matching row whatever its date. A search with no identifiers must send both. | [optional] [default to OffsetDateTime]
**to** | [**OffsetDateTime**](OffsetDateTime.md) | Last day of the range, inclusive, in the offset it is sent with. Optional for a search by identifiers; see From. | [optional] [default to OffsetDateTime]
**limit** | **Integer** | Maximum number of results to return per page. | [optional] [default to Integer]
**page** | **String** | Pagination token from a previous response NextPage or PreviousPage. Omit for the first page. | [optional] [default to String]
**status** | **String** | Publication statuses to filter by: one or more of Sent, Skipped, Failed separated by &#39;|&#39;, in any case, for example \&quot;Failed|Skipped\&quot;. A value outside that set is rejected. Optional. | [optional] [default to String]
**filter** | **String** | Filter expression to apply to the results, in the format \&quot;property operator value\&quot; (e.g., eq, ne, gt, lt), combined with \&quot;and\&quot;/\&quot;or\&quot; as needed. Filterable properties are transactionId, instanceName, runStartTime, instrumentName, instrumentType, instrumentId, tradeDate, settlementDate, skipReason, failureReason, failureStage, fileName, sentAt, portfolioScope, portfolioCode, runId and eventType (New, Amended, Cancelled, ...). PublicationStatus is not filterable here — use the Status body parameter instead. Dates are quoted ISO-8601. Destinations is not filterable. Comparing a field with null is rejected. Must remain the same across pages — the page token includes a hash of both filter and sortBy. | [optional] [default to String]
**sortBy** | **List&lt;String&gt;** | Up to two sortable fields, each optionally suffixed \&quot; ASC\&quot; or \&quot; DESC\&quot;. Sortable fields: transactionId, instanceName, runStartTime, instrumentName, instrumentType, instrumentId, tradeDate, settlementDate, eventType, skipReason, failureReason, failureStage, fileName, sentAt, portfolioScope, portfolioCode, runId. Deterministic tiebreakers are appended automatically: RunStartTime DESC, TransactionId ASC, BatchUuid ASC, FileName ASC, then an internal row id, so the order is always the same. Must remain the same across pages — the page token includes a hash of both filter and sortBy. | [optional] [default to List<String>]

```java
import com.finbourne.sdk.services.horizon.model.TpfTransactionSearchRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable List<String> transactionIds = new List<String>();
@javax.annotation.Nullable List<String> instrumentIdentifiers = new List<String>();
@javax.annotation.Nullable String instanceId = "example instanceId";
@javax.annotation.Nullable OffsetDateTime from = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime to = OffsetDateTime.now();
@javax.annotation.Nullable Integer limit = new Integer("100.00");
@javax.annotation.Nullable String page = "example page";
@javax.annotation.Nullable String status = "example status";
@javax.annotation.Nullable String filter = "example filter";
@javax.annotation.Nullable List<String> sortBy = new List<String>();


TpfTransactionSearchRequest tpfTransactionSearchRequestInstance = new TpfTransactionSearchRequest()
    .transactionIds(transactionIds)
    .instrumentIdentifiers(instrumentIdentifiers)
    .instanceId(instanceId)
    .from(from)
    .to(to)
    .limit(limit)
    .page(page)
    .status(status)
    .filter(filter)
    .sortBy(sortBy);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)