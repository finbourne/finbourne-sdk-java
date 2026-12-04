# com.finbourne.sdk.services.lusid.model.UpsertWithholdingTaxClaimDeadlineRequest
classname UpsertWithholdingTaxClaimDeadlineRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fund** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**taxMarket** | **String** | The tax market the deadline applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. | [default to String]
**effectiveAt** | **String** | The effective datetime or cut label of the deadline. The deadline applies to a claim whose pay date is on or after the UTC date of this datetime. With the fund and the tax market it identifies the deadline: a later effectiveAt for the same fund and tax market supersedes it from that date. | [default to String]
**deadlineMonths** | **Integer** | A withholding tax reclaim claim expires this whole number of months after its pay date, or after the end of the calendar year of its pay date, as the deadline basis says. It is from 0 to 1200. | [default to Integer]
**deadlineBasis** | **String** | The date the months count from: PayDate, the pay date of the claim, or EndOfPayDateYear, the end of the calendar year of the pay date. Available values: PayDate, EndOfPayDateYear. | [default to String]

```java
import com.finbourne.sdk.services.lusid.model.UpsertWithholdingTaxClaimDeadlineRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId fund = new ResourceId();
String taxMarket = "example taxMarket";
String effectiveAt = "example effectiveAt";
Integer deadlineMonths = new Integer("100.00");
String deadlineBasis = "example deadlineBasis";


UpsertWithholdingTaxClaimDeadlineRequest upsertWithholdingTaxClaimDeadlineRequestInstance = new UpsertWithholdingTaxClaimDeadlineRequest()
    .fund(fund)
    .taxMarket(taxMarket)
    .effectiveAt(effectiveAt)
    .deadlineMonths(deadlineMonths)
    .deadlineBasis(deadlineBasis);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)