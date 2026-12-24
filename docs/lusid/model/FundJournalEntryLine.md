# com.finbourne.sdk.services.lusid.model.FundJournalEntryLine
classname FundJournalEntryLine
A Journal Entry line entity specifically for fund valuation point lines.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accountingDate** | [**OffsetDateTime**](OffsetDateTime.md) | The Journal Entry Line accounting date. | [default to OffsetDateTime]
**activityDate** | [**OffsetDateTime**](OffsetDateTime.md) | The actual date of the activity. Differs from the accounting date when creating journals that would occur in a closed period. | [default to OffsetDateTime]
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**instrumentId** | **String** | To indicate the instrument of the transaction that the Journal Entry Line posted for, if applicable. | [default to String]
**instrumentScope** | **String** | The scope in which the Journal Entry Line instrument is in. | [default to String]
**subHoldingKeys** | [**Map&lt;String, PerpetualProperty&gt;**](PerpetualProperty.md) | The sub-holding properties which are part of the AccountingKey. | [optional] [default to Map<String, PerpetualProperty>]
**taxLotId** | **String** | If the holding type is &#39;B&#39; (settled cash balance), this is 1. Otherwise, this is the ID of a tax lot if applicable, or the source ID of the original transaction if not. | [optional] [default to String]
**generalLedgerAccountCode** | **String** | The code of the account in the general ledger the Journal Entry was posted to. | [default to String]
**local** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [default to CurrencyAndAmount]
**base** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [default to CurrencyAndAmount]
**units** | **java.math.BigDecimal** | Units held for the Journal Entry Line. | [default to java.math.BigDecimal]
**postingModuleCode** | **String** | The code of the posting module where the posting rules derived the Journal Entry lines. | [optional] [default to String]
**postingRule** | **String** | The rule generating the Journal Entry Line. | [default to String]
**postingRuleVersion** | **Integer** | The version of the rule generating the Journal Entry Line. Null where no rule matched the line. | [optional] [default to Integer]
**asAtDate** | [**OffsetDateTime**](OffsetDateTime.md) | The corresponding input date and time of the Transaction generating the Journal Entry Line. | [default to OffsetDateTime]
**activitiesDescription** | **String** | This would be the description of the business activities this Journal Entry Line is for. | [optional] [default to String]
**sourceType** | **String** | The type of source for the Journal Entry Line. Available values: LusidTransaction, LusidValuation, Manual, External. | [default to String]
**sourceId** | **String** | For the Lusid Source Type this will be the txn Id. For the rest will be what the user populates. | [default to String]
**properties** | [**Map&lt;String, Property&gt;**](Property.md) | A set of properties for the Abor. | [optional] [default to Map<String, Property>]
**movementName** | **String** | If the JE Line is generated from a transaction, the name of the side in the transaction type&#39;s movement. If from a valuation, this is &#39;MarkToMarket&#39;. | [optional] [default to String]
**txnType** | **String** | If the JE Line is generated from a transaction, the type of that transaction. Null where the line is not linked to a transaction, such as a valuation line. | [optional] [default to String]
**holdingType** | **String** | One of the LUSID holding types such as &#39;P&#39; for position or &#39;B&#39; for settled cash balance. | [default to String]
**economicBucket** | **String** | LUSID automatically categorises a JE Line into a broad economic bucket such as &#39;NA_Cost&#39; or &#39;PL_RealPriceGL&#39;. | [default to String]
**economicBucketComponent** | **String** | Sub bucket of the economic bucket. Premium/OID/MarketDiscount/AcquisitionPremium: the element of amortised cost realised on the line. CoreMarket: the realised price gain/loss in the local currency. CrossGainLoss: the realised gain/loss from the interaction of the price and FX movements. TradedInterest: interest bought or sold with the position, with variant &#39;Bought&#39; or &#39;Sold&#39;. Income/Expense: the line is the income or expense declared on the movement that produced it. Fee/Tax: the kind of charge declared on the movement, where the charge is a slice of a wider bucket such as &#39;CA_Capital&#39;, or of the income named by variant &#39;Coupon&#39; or &#39;Dividend&#39; on &#39;PL_Carry&#39;. ChargeableGain/IndexationAllowance/Rebasing1982: the split of a realised price gain under the UK chargeable-gains rules into the chargeable gain, the indexation allowance taken against it and, for a holding held on 31 March 1982, the rebasing difference; for a holding not in sterling the statutory gain is ChargeableGain plus the disposal&#39;s CrossGainLoss and PL_RealFXGL lines. Dilution: the dilution adjustment of a deal split into price components, on the line of the movement that reads Transaction/system/PriceComponentDilution. WashSaleDeferral: a loss the US wash sale rule disallows, on the ledger of a portfolio that elects the rule; on the date the replacement shares take the loss, lines of the same amount on their tax lot debit &#39;NA_Cost&#39; and credit &#39;PL_RealPriceGL&#39;, and credit &#39;NA_UnrealPriceGL&#39; and debit &#39;PL_UnrealPriceGL&#39; so that net assets do not move, and the lines are reversed when the replacement shares are sold. The &#39;PL_RealPriceGL&#39; line carries the variant &#39;ShortTerm&#39; or &#39;LongTerm&#39; for the tax holding period of the shares sold, and the other lines carry none. Where the term of a sale for tax differs from its term on the books, a pair of lines that sums to nil, on &#39;PL_RealPriceGL&#39; and on &#39;PL_RealFXGL&#39;, moves the sale&#39;s book gain or loss from the one variant to the other. The term for tax counts days and includes the holding period carried over from shares sold at a deferred loss. A lot taken on already carrying a disallowed loss (&#39;washSaleTakeOn&#39;) has no line with this component on the date it is taken on yet, and its sale writes the lines of the reversal alone. The component is to appear on the take-on as well, on lines of the amount carried that debit &#39;NA_Cost&#39;, credit &#39;NA_UnrealPriceGL&#39;, debit &#39;PL_UnrealPriceGL&#39; and credit &#39;PL_Other&#39;, because that loss was realised before the lot was taken on; for such a lot the lines of this component then do not sum to nil in each economic bucket. Available values: Undefined, Premium, OID, MarketDiscount, AcquisitionPremium, CoreMarket, CrossGainLoss, TradedInterest, Income, Expense, Fee, Tax, ChargeableGain, IndexationAllowance, Rebasing1982, Dilution, WashSaleDeferral. | [optional] [default to String]
**economicBucketVariant** | **String** | Further categorisation of a journal entry line. LongTerm/ShortTerm: based on whether the ActivityDate is more than a year after the purchase trade date. Bought/Sold: the direction of traded interest. Rounding: a cost normalisation line that removes a rounding difference. TradeDateToSettlementDate: FX gain/loss between trade date and settlement date. InLieuSubstitution: FX gain/loss from settling in a different currency when the original settlement currency is the portfolio base currency. Coupon/Dividend: the kind of income declared on the movement that produced the line, for the gross income line and for a Fee or Tax taken out of that income. Fee/Tax: the kind of charge declared on the movement that produced the line, where the whole line is the charge (&#39;PL_Fees&#39;, or &#39;PL_Carry&#39; with component &#39;Expense&#39;). DeemedDisposal: realised gain from rebasing a holding&#39;s cost to its value at a valuation point, without disposing of any units. Available values: Undefined, ShortTerm, LongTerm, Bought, Sold, TradeDateToSettlementDate, Rounding, InLieuSubstitution, Coupon, Dividend, Fee, Tax, DeemedDisposal. | [optional] [default to String]
**levels** | **List&lt;String&gt;** | Resolved data from the general ledger profile where the GeneralLedgerProfileCode is specified in the GetJournalEntryLines request body. | [optional] [default to List<String>]
**sourceLevels** | **List&lt;String&gt;** | Source data from the general ledger profile where the GeneralLedgerProfileCode is specified in the GetJournalEntryLines request body. | [optional] [default to List<String>]
**movementSign** | **String** | Indicates if the Journal Entry Line corresponds to a Long or Short movement. Available values: NA, Long, Short. | [optional] [default to String]
**holdingSign** | **String** | Indicates if the Journal Entry Line is operating against a Long or Short holding. Available values: NA, Long, Short. | [optional] [default to String]
**ledgerColumn** | **String** | Indicates if the Journal Entry Line is credit or debit. Available values: Debit, Credit. | [optional] [default to String]
**journalEntryLineType** | **String** | Indicates the Journal Entry Line type. Available values: Default, Reversal, TrueUp. | [optional] [default to String]
**shareClassBreakdowns** | [**List&lt;JournalEntryLineShareClassBreakdown&gt;**](JournalEntryLineShareClassBreakdown.md) | Share Class breakdown data for this Journal Entry Line. | [optional] [default to List<JournalEntryLineShareClassBreakdown>]
**custodianAccountId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**custodianAccountType** | **String** | Indicates the Account Type of the resolved Custodian Account for this Journal Entry Line. | [optional] [default to String]
**bucketMemberships** | [**List&lt;BucketMembership&gt;**](BucketMembership.md) | The bucket this Journal Entry Line is assigned to in each of the Fund Configuration&#39;s bucket sets that covers the NAV type, in bucket set definition order. Each bucket set classifies the line independently, so a line normally carries one entry per bucket set. | [optional] [default to List<BucketMembership>]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.sdk.services.lusid.model.FundJournalEntryLine;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime accountingDate = OffsetDateTime.now();
OffsetDateTime activityDate = OffsetDateTime.now();
ResourceId portfolioId = new ResourceId();
String instrumentId = "example instrumentId";
String instrumentScope = "example instrumentScope";
@javax.annotation.Nullable Map<String, PerpetualProperty> subHoldingKeys = new Map<String, PerpetualProperty>();
@javax.annotation.Nullable String taxLotId = "example taxLotId";
String generalLedgerAccountCode = "example generalLedgerAccountCode";
CurrencyAndAmount local = new CurrencyAndAmount();
CurrencyAndAmount base = new CurrencyAndAmount();
java.math.BigDecimal units = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable String postingModuleCode = "example postingModuleCode";
String postingRule = "example postingRule";
@javax.annotation.Nullable Integer postingRuleVersion = new Integer("100.00");
OffsetDateTime asAtDate = OffsetDateTime.now();
@javax.annotation.Nullable String activitiesDescription = "example activitiesDescription";
String sourceType = "example sourceType";
String sourceId = "example sourceId";
@javax.annotation.Nullable Map<String, Property> properties = new Map<String, Property>();
@javax.annotation.Nullable String movementName = "example movementName";
@javax.annotation.Nullable String txnType = "example txnType";
String holdingType = "example holdingType";
String economicBucket = "example economicBucket";
@javax.annotation.Nullable String economicBucketComponent = "example economicBucketComponent";
@javax.annotation.Nullable String economicBucketVariant = "example economicBucketVariant";
@javax.annotation.Nullable List<String> levels = new List<String>();
@javax.annotation.Nullable List<String> sourceLevels = new List<String>();
@javax.annotation.Nullable String movementSign = "example movementSign";
@javax.annotation.Nullable String holdingSign = "example holdingSign";
@javax.annotation.Nullable String ledgerColumn = "example ledgerColumn";
@javax.annotation.Nullable String journalEntryLineType = "example journalEntryLineType";
@javax.annotation.Nullable List<JournalEntryLineShareClassBreakdown> shareClassBreakdowns = new List<JournalEntryLineShareClassBreakdown>();
ResourceId custodianAccountId = new ResourceId();
@javax.annotation.Nullable String custodianAccountType = "example custodianAccountType";
@javax.annotation.Nullable List<BucketMembership> bucketMemberships = new List<BucketMembership>();
@javax.annotation.Nullable List<Link> links = new List<Link>();


FundJournalEntryLine fundJournalEntryLineInstance = new FundJournalEntryLine()
    .accountingDate(accountingDate)
    .activityDate(activityDate)
    .portfolioId(portfolioId)
    .instrumentId(instrumentId)
    .instrumentScope(instrumentScope)
    .subHoldingKeys(subHoldingKeys)
    .taxLotId(taxLotId)
    .generalLedgerAccountCode(generalLedgerAccountCode)
    .local(local)
    .base(base)
    .units(units)
    .postingModuleCode(postingModuleCode)
    .postingRule(postingRule)
    .postingRuleVersion(postingRuleVersion)
    .asAtDate(asAtDate)
    .activitiesDescription(activitiesDescription)
    .sourceType(sourceType)
    .sourceId(sourceId)
    .properties(properties)
    .movementName(movementName)
    .txnType(txnType)
    .holdingType(holdingType)
    .economicBucket(economicBucket)
    .economicBucketComponent(economicBucketComponent)
    .economicBucketVariant(economicBucketVariant)
    .levels(levels)
    .sourceLevels(sourceLevels)
    .movementSign(movementSign)
    .holdingSign(holdingSign)
    .ledgerColumn(ledgerColumn)
    .journalEntryLineType(journalEntryLineType)
    .shareClassBreakdowns(shareClassBreakdowns)
    .custodianAccountId(custodianAccountId)
    .custodianAccountType(custodianAccountType)
    .bucketMemberships(bucketMemberships)
    .links(links);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)