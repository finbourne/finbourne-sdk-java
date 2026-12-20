# com.finbourne.sdk.services.lusid.model.TaxTakeOnCheckRecordRow
classname TaxTakeOnCheckRecordRow
One record behind a side of a take-on reconciliation check.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**side** | **String** | Expected for a record of the take-on as loaded, Actual for a LUSID record. | [optional] [default to String]
**recordType** | **String** | The kind of record: LoadedTaxLot, LoadedAddition, Transaction, TaxLot, Addition or Holding. | [optional] [default to String]
**recordId** | **String** | The identifier of the record: a loaded lot or addition, a transaction id or a tax lot id. | [optional] [default to String]
**fundId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**instrumentId** | **String** | The LUSID unique identifier of the instrument. Absent on a fund-level row. | [optional] [default to String]
**poolRole** | **String** | The chargeable gains role of the pool record: Section104Pool, Holding1982 or Holding1965. Absent on a holding-level row. | [optional] [default to String]
**date** | [**OffsetDateTime**](OffsetDateTime.md) | The date of the record: the purchase date of a lot, the date of an addition or the date of a transaction. | [optional] [default to OffsetDateTime]
**units** | **java.math.BigDecimal** | The units of the record, where it carries units. | [optional] [default to java.math.BigDecimal]
**amount** | **java.math.BigDecimal** | The amount of the record in the figure the check compares, where it carries one. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.TaxTakeOnCheckRecordRow;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String side = "example side";
@javax.annotation.Nullable String recordType = "example recordType";
@javax.annotation.Nullable String recordId = "example recordId";
ResourceId fundId = new ResourceId();
ResourceId portfolioId = new ResourceId();
@javax.annotation.Nullable String instrumentId = "example instrumentId";
@javax.annotation.Nullable String poolRole = "example poolRole";
@javax.annotation.Nullable OffsetDateTime date = OffsetDateTime.now();
@javax.annotation.Nullable java.math.BigDecimal units = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal amount = new java.math.BigDecimal("100.00");


TaxTakeOnCheckRecordRow taxTakeOnCheckRecordRowInstance = new TaxTakeOnCheckRecordRow()
    .side(side)
    .recordType(recordType)
    .recordId(recordId)
    .fundId(fundId)
    .portfolioId(portfolioId)
    .instrumentId(instrumentId)
    .poolRole(poolRole)
    .date(date)
    .units(units)
    .amount(amount);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)