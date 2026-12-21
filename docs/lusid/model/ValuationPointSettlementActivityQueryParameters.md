# com.finbourne.sdk.services.lusid.model.ValuationPointSettlementActivityQueryParameters
classname ValuationPointSettlementActivityQueryParameters

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start** | [**DateOrDiaryEntry**](DateOrDiaryEntry.md) |  | [optional] [default to DateOrDiaryEntry]
**end** | [**DateOrDiaryEntry**](DateOrDiaryEntry.md) |  | [default to DateOrDiaryEntry]
**variant** | **String** | The variant of the end valuation point, which can only be given when it is an Estimate. | [optional] [default to String]
**filter** | **String** | Expression to filter the results. Every field returned can be filtered on, as can every property asked for, for example \&quot;settlementActivity.activityBasis eq &#39;Instruction&#39;\&quot;. | [optional] [default to String]
**transactionPropertyKeys** | **List&lt;String&gt;** | Property keys from the &#39;Transaction&#39; domain to decorate onto each row&#39;s transaction. | [optional] [default to List<String>]
**settlementInstructionPropertyKeys** | **List&lt;String&gt;** | Property keys from the &#39;SettlementInstruction&#39; domain to decorate onto each row&#39;s settlement instruction. | [optional] [default to List<String>]
**custodianAccountPropertyKeys** | **List&lt;String&gt;** | Property keys from the &#39;CustodianAccount&#39; domain to decorate onto each row&#39;s custodian account. | [optional] [default to List<String>]
**instrumentPropertyKeys** | **List&lt;String&gt;** | Property keys from the &#39;Instrument&#39; domain to decorate onto each row, for the instrument it settles. | [optional] [default to List<String>]
**portfolioPropertyKeys** | **List&lt;String&gt;** | Property keys from the &#39;Portfolio&#39; domain to decorate onto each row, for its portfolio. | [optional] [default to List<String>]
**limit** | **Integer** | When paginating, limit the number of returned results to this many. Defaults to 100 if not specified. | [optional] [default to Integer]
**page** | **String** | The pagination token to use to continue listing settlement activity from a previous call. The other fields must be as they were in that call. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.ValuationPointSettlementActivityQueryParameters;
import java.util.*;
import java.lang.System;
import java.net.URI;

DateOrDiaryEntry start = new DateOrDiaryEntry();
DateOrDiaryEntry end = new DateOrDiaryEntry();
@javax.annotation.Nullable String variant = "example variant";
@javax.annotation.Nullable String filter = "example filter";
@javax.annotation.Nullable List<String> transactionPropertyKeys = new List<String>();
@javax.annotation.Nullable List<String> settlementInstructionPropertyKeys = new List<String>();
@javax.annotation.Nullable List<String> custodianAccountPropertyKeys = new List<String>();
@javax.annotation.Nullable List<String> instrumentPropertyKeys = new List<String>();
@javax.annotation.Nullable List<String> portfolioPropertyKeys = new List<String>();
@javax.annotation.Nullable Integer limit = new Integer("100.00");
@javax.annotation.Nullable String page = "example page";


ValuationPointSettlementActivityQueryParameters valuationPointSettlementActivityQueryParametersInstance = new ValuationPointSettlementActivityQueryParameters()
    .start(start)
    .end(end)
    .variant(variant)
    .filter(filter)
    .transactionPropertyKeys(transactionPropertyKeys)
    .settlementInstructionPropertyKeys(settlementInstructionPropertyKeys)
    .custodianAccountPropertyKeys(custodianAccountPropertyKeys)
    .instrumentPropertyKeys(instrumentPropertyKeys)
    .portfolioPropertyKeys(portfolioPropertyKeys)
    .limit(limit)
    .page(page);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)