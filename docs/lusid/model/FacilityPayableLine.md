# com.finbourne.sdk.services.lusid.model.FacilityPayableLine
classname FacilityPayableLine
A principal line on the facility payable in a Fund's journal.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | [**OffsetDateTime**](OffsetDateTime.md) | The line&#39;s activity date. | [default to OffsetDateTime]
**principal** | **java.math.BigDecimal** | The principal the line puts on the payable: positive for a draw, negative for a repayment. | [default to java.math.BigDecimal]
**currency** | **String** | The currency of the line. | [default to String]
**generalLedgerAccountCode** | **String** | The general ledger account the Fund&#39;s posting rules mapped the line to. Absent when no rule mapped it. | [optional] [default to String]
**transactionId** | **String** | The transaction that booked the line. | [default to String]
**facilityId** | **String** | The Facility the transaction names. Absent when it names none. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.FacilityPayableLine;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime date = OffsetDateTime.now();
java.math.BigDecimal principal = new java.math.BigDecimal("100.00");
String currency = "example currency";
@javax.annotation.Nullable String generalLedgerAccountCode = "example generalLedgerAccountCode";
String transactionId = "example transactionId";
@javax.annotation.Nullable String facilityId = "example facilityId";


FacilityPayableLine facilityPayableLineInstance = new FacilityPayableLine()
    .date(date)
    .principal(principal)
    .currency(currency)
    .generalLedgerAccountCode(generalLedgerAccountCode)
    .transactionId(transactionId)
    .facilityId(facilityId);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)