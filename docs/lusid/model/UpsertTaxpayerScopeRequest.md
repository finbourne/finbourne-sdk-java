# com.finbourne.sdk.services.lusid.model.UpsertTaxpayerScopeRequest
classname UpsertTaxpayerScopeRequest
The request used to create a Taxpayer Scope, or to replace all of its options from an effective datetime.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**displayName** | **String** | The name of the taxpayer. Filterable. | [default to String]
**description** | **String** | A description of the taxpayer. Optional. Filterable. | [optional] [default to String]
**windowDaysBefore** | **Integer** | The number of days before a loss sale in which an acquisition is a replacement, from 0 to 365. Defaults to 30 if not specified. | [optional] [default to Integer]
**windowDaysAfter** | **Integer** | The number of days after a loss sale in which an acquisition is a replacement, from 0 to 365. Defaults to 30 if not specified. | [optional] [default to Integer]
**inScopeInstrumentTypes** | **List&lt;String&gt;** | The instrument types the loss deferral rule is applied to, for example &#39;Equity&#39;. Letters and digits only, at most 100 entries. An empty list leaves the choice to the defaults of the regime. | [optional] [default to List<String>]
**exceptionOnlyInstrumentTypes** | **List&lt;String&gt;** | The instrument types that are raised as an exception for review and never matched automatically. Letters and digits only, at most 100 entries. An instrument type cannot also be in inScopeInstrumentTypes. | [optional] [default to List<String>]
**includeDigitalAssets** | **Boolean** | Whether the loss deferral rule is applied to spot digital assets. Defaults to false if not specified. | [optional] [default to Boolean]
**taxYearEnd** | [**TaxpayerScopeTaxYearEnd**](TaxpayerScopeTaxYearEnd.md) |  | [optional] [default to TaxpayerScopeTaxYearEnd]
**equivalenceGroupDatasetId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**effectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) | The effective datetime from which the options apply. Defaults to the current LUSID system datetime if not specified. | [optional] [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.lusid.model.UpsertTaxpayerScopeRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String displayName = "example displayName";
@javax.annotation.Nullable String description = "example description";
@javax.annotation.Nullable Integer windowDaysBefore = new Integer("100.00");
@javax.annotation.Nullable Integer windowDaysAfter = new Integer("100.00");
@javax.annotation.Nullable List<String> inScopeInstrumentTypes = new List<String>();
@javax.annotation.Nullable List<String> exceptionOnlyInstrumentTypes = new List<String>();
@javax.annotation.Nullable Boolean includeDigitalAssets = true;
TaxpayerScopeTaxYearEnd taxYearEnd = new TaxpayerScopeTaxYearEnd();
ResourceId equivalenceGroupDatasetId = new ResourceId();
@javax.annotation.Nullable OffsetDateTime effectiveAt = OffsetDateTime.now();


UpsertTaxpayerScopeRequest upsertTaxpayerScopeRequestInstance = new UpsertTaxpayerScopeRequest()
    .displayName(displayName)
    .description(description)
    .windowDaysBefore(windowDaysBefore)
    .windowDaysAfter(windowDaysAfter)
    .inScopeInstrumentTypes(inScopeInstrumentTypes)
    .exceptionOnlyInstrumentTypes(exceptionOnlyInstrumentTypes)
    .includeDigitalAssets(includeDigitalAssets)
    .taxYearEnd(taxYearEnd)
    .equivalenceGroupDatasetId(equivalenceGroupDatasetId)
    .effectiveAt(effectiveAt);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)