# com.finbourne.sdk.services.lusid.model.TaxTakeOnLoadedRecord
classname TaxTakeOnLoadedRecord
One record of a chargeable gains take-on as it was loaded: a tax lot, or an addition to a 1982 holding.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recordId** | **String** | The identifier of the loaded record, unique within a response. | [optional] [default to String]
**recordType** | **String** | LoadedTaxLot for a tax lot of the take-on, LoadedAddition for an addition to a 1982 holding. | [optional] [default to String]
**fundId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**instrumentId** | **String** | The LUSID unique identifier of the instrument. Absent on a fund-level row. | [optional] [default to String]
**poolRole** | **String** | The chargeable gains role of the pool record: Section104Pool, Holding1982 or Holding1965. Absent on a holding-level row. | [optional] [default to String]
**loadedEffectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) | The effective datetime the record was loaded at. | [optional] [default to OffsetDateTime]
**loadedAsAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt the record was loaded at. | [optional] [default to OffsetDateTime]
**date** | [**OffsetDateTime**](OffsetDateTime.md) | The purchase date of a loaded lot, or the date of an addition. | [optional] [default to OffsetDateTime]
**units** | **java.math.BigDecimal** | The units of a loaded lot. Absent on an addition. | [optional] [default to java.math.BigDecimal]
**cost** | **java.math.BigDecimal** | The cost of a loaded lot in the portfolio&#39;s base currency, or the cost of an addition. | [optional] [default to java.math.BigDecimal]
**indexation** | **java.math.BigDecimal** | The indexation allowance loaded with the record. Absent when none was loaded. | [optional] [default to java.math.BigDecimal]
**indexedTo** | [**OffsetDateTime**](OffsetDateTime.md) | The date the loaded indexation runs to. Absent when none was loaded. | [optional] [default to OffsetDateTime]
**originalCost** | **java.math.BigDecimal** | The original cost of a 1982 or 1965 holding. Absent when none was loaded. | [optional] [default to java.math.BigDecimal]
**marketValue1982** | **java.math.BigDecimal** | The 31 March 1982 market value of a 1982 or 1965 holding. Absent when none was loaded. | [optional] [default to java.math.BigDecimal]
**rebasingElection** | **Boolean** | Whether a rebasing election was loaded with the record. Absent when none was loaded. | [optional] [default to Boolean]
**paidCost** | **java.math.BigDecimal** | The cost paid for an addition, where it differs from its cost. Absent when none was loaded. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.TaxTakeOnLoadedRecord;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String recordId = "example recordId";
@javax.annotation.Nullable String recordType = "example recordType";
ResourceId fundId = new ResourceId();
ResourceId portfolioId = new ResourceId();
@javax.annotation.Nullable String instrumentId = "example instrumentId";
@javax.annotation.Nullable String poolRole = "example poolRole";
OffsetDateTime loadedEffectiveAt = OffsetDateTime.now();
OffsetDateTime loadedAsAt = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime date = OffsetDateTime.now();
@javax.annotation.Nullable java.math.BigDecimal units = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal cost = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal indexation = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable OffsetDateTime indexedTo = OffsetDateTime.now();
@javax.annotation.Nullable java.math.BigDecimal originalCost = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal marketValue1982 = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable Boolean rebasingElection = true;
@javax.annotation.Nullable java.math.BigDecimal paidCost = new java.math.BigDecimal("100.00");


TaxTakeOnLoadedRecord taxTakeOnLoadedRecordInstance = new TaxTakeOnLoadedRecord()
    .recordId(recordId)
    .recordType(recordType)
    .fundId(fundId)
    .portfolioId(portfolioId)
    .instrumentId(instrumentId)
    .poolRole(poolRole)
    .loadedEffectiveAt(loadedEffectiveAt)
    .loadedAsAt(loadedAsAt)
    .date(date)
    .units(units)
    .cost(cost)
    .indexation(indexation)
    .indexedTo(indexedTo)
    .originalCost(originalCost)
    .marketValue1982(marketValue1982)
    .rebasingElection(rebasingElection)
    .paidCost(paidCost);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)