# com.finbourne.sdk.services.lusid.model.ValuationPointSettlementActivity
classname ValuationPointSettlementActivity

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**journalEntryAction** | **String** | Default for activity settled in the period. Reversal and TrueUp for the correction of activity dated in a period accepted before it: what was reported and is no longer so, and what replaced it. Available values: Default, Reversal, TrueUp. | [default to String]
**accountingDate** | [**OffsetDateTime**](OffsetDateTime.md) | The activity date of a Default row. The start of the period a Reversal or TrueUp row is reported in. | [default to OffsetDateTime]
**originalValuationPointCode** | **String** | The valuation point whose period contains the activity date of a Reversal or TrueUp row. Not populated for a Default row. | [optional] [default to String]
**correctionReason** | **String** | Why a Reversal or TrueUp row is reported: TransactionBackdated, TransactionAmended, TransactionCancelled, InstructionAdded, InstructionAmended, InstructionCancelled, InstructionRejected, AutomaticCancelled, EventAdded, EventAmended, EventCancelled or EntitlementChanged. EventAdded is an event that did not exist when the period was accepted, and EventAmended one that did and has changed since. Not populated for a Default row. Available values: TransactionBackdated, TransactionAmended, TransactionCancelled, InstructionAdded, InstructionAmended, InstructionCancelled, InstructionRejected, AutomaticCancelled, EventAmended, EventCancelled, EntitlementChanged, EventAdded. | [optional] [default to String]
**settlementCurrency** | **String** | The ISO code of the currency the cash settled in. For a settlement in lieu this is the currency paid. | [optional] [default to String]
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**settlementActivity** | [**SettlementActivity**](SettlementActivity.md) |  | [default to SettlementActivity]
**properties** | [**Map&lt;String, Property&gt;**](Property.md) | The requested properties of the instrument the activity settles, and of its portfolio. Not populated when none are asked for. | [optional] [default to Map<String, Property>]

```java
import com.finbourne.sdk.services.lusid.model.ValuationPointSettlementActivity;
import java.util.*;
import java.lang.System;
import java.net.URI;

String journalEntryAction = "example journalEntryAction";
OffsetDateTime accountingDate = OffsetDateTime.now();
@javax.annotation.Nullable String originalValuationPointCode = "example originalValuationPointCode";
@javax.annotation.Nullable String correctionReason = "example correctionReason";
@javax.annotation.Nullable String settlementCurrency = "example settlementCurrency";
ResourceId portfolioId = new ResourceId();
SettlementActivity settlementActivity = new SettlementActivity();
@javax.annotation.Nullable Map<String, Property> properties = new Map<String, Property>();


ValuationPointSettlementActivity valuationPointSettlementActivityInstance = new ValuationPointSettlementActivity()
    .journalEntryAction(journalEntryAction)
    .accountingDate(accountingDate)
    .originalValuationPointCode(originalValuationPointCode)
    .correctionReason(correctionReason)
    .settlementCurrency(settlementCurrency)
    .portfolioId(portfolioId)
    .settlementActivity(settlementActivity)
    .properties(properties);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)