# com.finbourne.sdk.services.lusid.model.RecResultSettlementActivityItem
classname RecResultSettlementActivityItem
A settlement-activity item within a rec result. Names the portfolio, the activity's instrument and the settled  transaction's resolved instrument alongside, for display.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**portfolioDisplayName** | **String** | The display name of the item&#39;s portfolio, as it stood at the asAt the run read its data. Null where the run did not read it. | [optional] [default to String]
**activityId** | **String** | The settlement activity identifier. | [optional] [default to String]
**activityInstrumentScope** | **String** | The scope of the settlement activity&#39;s instrument. Null where the source does not state one. | [optional] [default to String]
**activityLusidInstrumentId** | **String** | The LUID of the settlement activity&#39;s instrument. Null where the source does not state it. | [optional] [default to String]
**activityInstrumentName** | **String** | The name of the settlement activity&#39;s instrument, as it stood at the asAt the run read its data. Null where the run did not resolve it. | [optional] [default to String]
**transactionId** | **String** | The transaction identifier. | [optional] [default to String]
**transactionInstrumentScope** | **String** | The scope of the transaction&#39;s resolved instrument. Null where the source does not state one. | [optional] [default to String]
**transactionLusidInstrumentId** | **String** | The LUID of the transaction&#39;s resolved instrument. Null where the source does not state it. | [optional] [default to String]
**transactionInstrumentName** | **String** | The name of the transaction&#39;s resolved instrument, as it stood at the asAt the run read its data. Null where the run did not resolve it. | [optional] [default to String]
**settlementInstructionId** | **String** | The settlement instruction identifier. | [optional] [default to String]
**holdingImpacts** | [**List&lt;RecResultHoldingImpact&gt;**](RecResultHoldingImpact.md) | The holdings, and where the source states them the tax lots, the item impacted. A distinct set ordered by holdingId, then taxLotId, then holdingType; may be empty. An input transaction has not run the movements engine and impacts nothing yet. | [default to List<RecResultHoldingImpact>]
**itemType** | **String** | The polymorphic item-type discriminator: Holding, ValuedHolding, Transaction, SettlementActivity, RelationalDataPoint or the entity type of a LusidEntity rec. Names the item rather than the rec type: Holding and CashHolding recs produce Holding items, a Valuation rec produces ValuedHolding items, both transaction rec types produce Transaction items, and a relational dataset side produces RelationalDataPoint items whatever the rec type. A LusidEntity rec produces items of its entity type, for example Instrument items. Available values: SettlementActivity, Holding, Transaction, ValuedHolding, RelationalDataPoint, Instrument, LegalEntity, Portfolio, CustomEntity, Person. | [default to String]
**ruleAndAttributeValues** | **Map&lt;String, String&gt;** | The core rule, aggregate rule and supplemental attribute values for the item, keyed by name. | [optional] [default to Map<String, String>]
**writebackSuggestions** | [**List&lt;WritebackSuggestion&gt;**](WritebackSuggestion.md) | The writebacks suggested against this item, as configured by the matching ruleset&#39;s writebackConfigurations. Only ever populated on target-side items. Suggestions only: a user is expected to review them before acting. Required, but may be empty. | [readonly] [default to List<WritebackSuggestion>]

```java
import com.finbourne.sdk.services.lusid.model.RecResultSettlementActivityItem;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId portfolioId = new ResourceId();
@javax.annotation.Nullable String portfolioDisplayName = "example portfolioDisplayName";
@javax.annotation.Nullable String activityId = "example activityId";
@javax.annotation.Nullable String activityInstrumentScope = "example activityInstrumentScope";
@javax.annotation.Nullable String activityLusidInstrumentId = "example activityLusidInstrumentId";
@javax.annotation.Nullable String activityInstrumentName = "example activityInstrumentName";
@javax.annotation.Nullable String transactionId = "example transactionId";
@javax.annotation.Nullable String transactionInstrumentScope = "example transactionInstrumentScope";
@javax.annotation.Nullable String transactionLusidInstrumentId = "example transactionLusidInstrumentId";
@javax.annotation.Nullable String transactionInstrumentName = "example transactionInstrumentName";
@javax.annotation.Nullable String settlementInstructionId = "example settlementInstructionId";
List<RecResultHoldingImpact> holdingImpacts = new List<RecResultHoldingImpact>();
String itemType = "example itemType";
@javax.annotation.Nullable Map<String, String> ruleAndAttributeValues = new Map<String, String>();
List<WritebackSuggestion> writebackSuggestions = new List<WritebackSuggestion>();


RecResultSettlementActivityItem recResultSettlementActivityItemInstance = new RecResultSettlementActivityItem()
    .portfolioId(portfolioId)
    .portfolioDisplayName(portfolioDisplayName)
    .activityId(activityId)
    .activityInstrumentScope(activityInstrumentScope)
    .activityLusidInstrumentId(activityLusidInstrumentId)
    .activityInstrumentName(activityInstrumentName)
    .transactionId(transactionId)
    .transactionInstrumentScope(transactionInstrumentScope)
    .transactionLusidInstrumentId(transactionLusidInstrumentId)
    .transactionInstrumentName(transactionInstrumentName)
    .settlementInstructionId(settlementInstructionId)
    .holdingImpacts(holdingImpacts)
    .itemType(itemType)
    .ruleAndAttributeValues(ruleAndAttributeValues)
    .writebackSuggestions(writebackSuggestions);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)