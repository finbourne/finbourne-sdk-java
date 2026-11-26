# com.finbourne.sdk.services.lusid.model.ManagementFeePrepaidSplit
classname ManagementFeePrepaidSplit
One partner line's prepaid management fee period, as a re-split found it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prepaidRunId** | **String** | The fee run that prepaid the period. | [default to String]
**investorRecordId** | **String** | The investor record the fee belongs to. | [default to String]
**commitmentLineId** | **String** | The partner&#39;s register line. | [default to String]
**periodStart** | [**OffsetDateTime**](OffsetDateTime.md) | The start of the prepaid period, exclusive. | [default to OffsetDateTime]
**periodEnd** | [**OffsetDateTime**](OffsetDateTime.md) | The end of the prepaid period, inclusive. | [default to OffsetDateTime]
**wasStale** | **Boolean** | Whether the split the fund&#39;s books held between the fee payable and the receivable from the manager was out of date: deriving it again from the prepayment, the accruals and the payments to the manager changed it. | [default to Boolean]
**isCurrent** | **Boolean** | Whether the split the fund&#39;s books now hold is the one derived from the period&#39;s prepayment, accruals and payments to the manager. False only on a dry run over an out of date split. | [default to Boolean]
**paymentTransactionIds** | **List&lt;String&gt;** | The payments to the manager in the period booked or amended since its split was last derived. A cancelled payment cannot be named. | [default to List<String>]

```java
import com.finbourne.sdk.services.lusid.model.ManagementFeePrepaidSplit;
import java.util.*;
import java.lang.System;
import java.net.URI;

String prepaidRunId = "example prepaidRunId";
String investorRecordId = "example investorRecordId";
String commitmentLineId = "example commitmentLineId";
OffsetDateTime periodStart = OffsetDateTime.now();
OffsetDateTime periodEnd = OffsetDateTime.now();
Boolean wasStale = true;
Boolean isCurrent = true;
List<String> paymentTransactionIds = new List<String>();


ManagementFeePrepaidSplit managementFeePrepaidSplitInstance = new ManagementFeePrepaidSplit()
    .prepaidRunId(prepaidRunId)
    .investorRecordId(investorRecordId)
    .commitmentLineId(commitmentLineId)
    .periodStart(periodStart)
    .periodEnd(periodEnd)
    .wasStale(wasStale)
    .isCurrent(isCurrent)
    .paymentTransactionIds(paymentTransactionIds);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)