# com.finbourne.sdk.services.lusid.model.TaxChange
classname TaxChange

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **String** | An identifier unique within a read, built from the level and the item id. | [default to String]
**level** | **String** | The level of the tax records the item sits at. Available values: ReturnLine, Provision, PoolRecord, Holding, DisposalMatch, Classification, Acknowledgement. A Provision is that of one valuation point of the Tax NAV type and a Classification that of one instrument. An Acknowledgement is not a tax record: it is an acknowledgement of the late changes to a Final return, always Added, with the digest acknowledged and the reason as its fields and who acknowledged and when on its cause. | [default to String]
**itemId** | **String** | The identity of the item within its level, the same at both as-at times. Pass it as itemId, with the level, to compare the one item. A ReturnLine is LineA, LineD or LineLR; a Provision is navTypeCode:valuationPointCode; a Holding is portfolioScope/portfolioCode:instrument; a PoolRecord is a Holding&#39;s id followed by :role; a DisposalMatch is portfolioScope/portfolioCode:transactionId:instrument:matchRule; a Classification is the instrument; an Acknowledgement is its place among the period&#39;s acknowledgements, as six digits. | [default to String]
**changeType** | **String** | How the item differs between the two as-at times. Available values: Added (known only at toAsAt), Removed (known only at fromAsAt), Changed. | [default to String]
**taxPeriod** | [**TaxAccountingPeriod**](TaxAccountingPeriod.md) |  | [default to TaxAccountingPeriod]
**periodClosed** | **Boolean** | Whether the period&#39;s tax return was Final at toAsAt. | [default to Boolean]
**portfolio** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**instrumentId** | **String** | The LUSID unique identifier of the item&#39;s instrument. Absent for an item with no instrument. | [optional] [default to String]
**instrumentName** | **String** | The name of the item&#39;s instrument at toAsAt. Absent for an item with no instrument. | [optional] [default to String]
**description** | **String** | A description of the item. | [default to String]
**fields** | [**List&lt;TaxChangeField&gt;**](TaxChangeField.md) | Every figure of the item at the two as-at times, whether or not it changed. | [default to List<TaxChangeField>]
**causes** | [**List&lt;TaxChangeCause&gt;**](TaxChangeCause.md) | The changes written after fromAsAt and no later than toAsAt that explain the row. Empty where no cause can be attributed. More than one where several changes explain it. | [default to List<TaxChangeCause>]

```java
import com.finbourne.sdk.services.lusid.model.TaxChange;
import java.util.*;
import java.lang.System;
import java.net.URI;

String id = "example id";
String level = "example level";
String itemId = "example itemId";
String changeType = "example changeType";
TaxAccountingPeriod taxPeriod = new TaxAccountingPeriod();
Boolean periodClosed = true;
ResourceId portfolio = new ResourceId();
@javax.annotation.Nullable String instrumentId = "example instrumentId";
@javax.annotation.Nullable String instrumentName = "example instrumentName";
String description = "example description";
List<TaxChangeField> fields = new List<TaxChangeField>();
List<TaxChangeCause> causes = new List<TaxChangeCause>();


TaxChange taxChangeInstance = new TaxChange()
    .id(id)
    .level(level)
    .itemId(itemId)
    .changeType(changeType)
    .taxPeriod(taxPeriod)
    .periodClosed(periodClosed)
    .portfolio(portfolio)
    .instrumentId(instrumentId)
    .instrumentName(instrumentName)
    .description(description)
    .fields(fields)
    .causes(causes);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)