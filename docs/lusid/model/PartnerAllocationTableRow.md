# com.finbourne.sdk.services.lusid.model.PartnerAllocationTableRow
classname PartnerAllocationTableRow
One row of a partner allocation table: the amount of the period's profit and loss in one allocation bucket that  an investor record takes exactly.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**investorRecordId** | **String** | The investor record the amount is for. | [default to String]
**bucket** | **String** | The allocation bucket of the fund&#39;s allocation bucket set the amount is in. | [default to String]
**amount** | **java.math.BigDecimal** | The amount the investor record takes exactly, in the fund&#39;s currency, signed as the partner&#39;s capital moves. | [default to java.math.BigDecimal]
**lineId** | **String** | The register line the amount is for, where the row names one. | [optional] [default to String]
**currency** | **String** | The currency of the amount, where the row states one. The amount is in the fund&#39;s currency, so a dry run refuses a row that states another. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.PartnerAllocationTableRow;
import java.util.*;
import java.lang.System;
import java.net.URI;

String investorRecordId = "example investorRecordId";
String bucket = "example bucket";
java.math.BigDecimal amount = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable String lineId = "example lineId";
@javax.annotation.Nullable String currency = "example currency";


PartnerAllocationTableRow partnerAllocationTableRowInstance = new PartnerAllocationTableRow()
    .investorRecordId(investorRecordId)
    .bucket(bucket)
    .amount(amount)
    .lineId(lineId)
    .currency(currency);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)