# com.finbourne.sdk.services.lusid.model.RegistryLine
classname RegistryLine
A line of a portfolio's registry: a partner register line with the fields of a holding row and its capital  balances. Registry lines are never holdings, so a line here is absent from the portfolio's holdings.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**instrumentScope** | **String** | The scope in which the line&#39;s capital-interest instrument is in. | [optional] [default to String]
**instrumentUid** | **String** | The unique Lusid Instrument Id (LUID) of the capital-interest instrument of the line. | [default to String]
**subHoldingKeys** | [**Map&lt;String, PerpetualProperty&gt;**](PerpetualProperty.md) | The sub-holding properties which identify the holding. Each property will be from the &#39;Transaction&#39; domain. These are configured on a transaction portfolio. | [optional] [default to Map<String, PerpetualProperty>]
**properties** | [**Map&lt;String, Property&gt;**](Property.md) | The properties which have been requested to be decorated onto the line. These will be from the &#39;Instrument&#39; or &#39;Holding&#39; domain; the capital balances are available as &#39;Holding/system&#39; properties when requested by key. | [optional] [default to Map<String, Property>]
**holdingType** | **String** | The code for the type of the holding e.g. P, B, C, R, F etc. | [default to String]
**holdingTypeName** | **String** | The decoded type of the holding e.g. Position, Balance, CashCommitment, Receivable, ForwardFX etc. | [optional] [default to String]
**units** | **java.math.BigDecimal** | The number of units of the line, one per open line. | [default to java.math.BigDecimal]
**settledUnits** | **java.math.BigDecimal** | The number of settled units of the line. | [default to java.math.BigDecimal]
**cost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [default to CurrencyAndAmount]
**costPortfolioCcy** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [default to CurrencyAndAmount]
**currency** | **String** | The commitment currency of the line. | [optional] [default to String]
**holdingId** | **Long** | A single identifier for the line within the portfolio, constructed from the LusidInstrumentId, sub-holding keys and currency. | [optional] [default to Long]
**investorRecordId** | **String** | The identifier of the investor record the line belongs to, as the partners register serves it: the value of its Instrument/default/FundEntityId property when it has one, otherwise the InvestorEntityId its CapitalInterest declares when that is a single value, otherwise its LUSID instrument id. An InvestorEntityId in the &#39;idTypeScope/idTypeCode/value&#39; form is served as the LUSID instrument id until the partner routes accept that form. | [default to String]
**commitmentLineId** | **String** | The identifier of the commitment (register) line, as its capital-interest instrument declares it. | [default to String]
**committed** | **java.math.BigDecimal** | The committed capital, in the commitment currency. | [default to java.math.BigDecimal]
**uncalledCommitment** | **java.math.BigDecimal** | The commitment not yet called, in the commitment currency. | [default to java.math.BigDecimal]
**paidIn** | **java.math.BigDecimal** | The capital paid in, in the commitment currency. | [default to java.math.BigDecimal]
**returned** | **java.math.BigDecimal** | The capital returned, in the commitment currency. | [default to java.math.BigDecimal]
**recallable** | **java.math.BigDecimal** | The returned capital that may be recalled, in the commitment currency. | [default to java.math.BigDecimal]
**unfunded** | **java.math.BigDecimal** | The unfunded commitment: the uncalled commitment plus the recallable capital, in the commitment currency. | [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.RegistryLine;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId portfolioId = new ResourceId();
@javax.annotation.Nullable String instrumentScope = "example instrumentScope";
String instrumentUid = "example instrumentUid";
@javax.annotation.Nullable Map<String, PerpetualProperty> subHoldingKeys = new Map<String, PerpetualProperty>();
@javax.annotation.Nullable Map<String, Property> properties = new Map<String, Property>();
String holdingType = "example holdingType";
@javax.annotation.Nullable String holdingTypeName = "example holdingTypeName";
java.math.BigDecimal units = new java.math.BigDecimal("100.00");
java.math.BigDecimal settledUnits = new java.math.BigDecimal("100.00");
CurrencyAndAmount cost = new CurrencyAndAmount();
CurrencyAndAmount costPortfolioCcy = new CurrencyAndAmount();
@javax.annotation.Nullable String currency = "example currency";
@javax.annotation.Nullable Long holdingId = new Long("100.00");
String investorRecordId = "example investorRecordId";
String commitmentLineId = "example commitmentLineId";
java.math.BigDecimal committed = new java.math.BigDecimal("100.00");
java.math.BigDecimal uncalledCommitment = new java.math.BigDecimal("100.00");
java.math.BigDecimal paidIn = new java.math.BigDecimal("100.00");
java.math.BigDecimal returned = new java.math.BigDecimal("100.00");
java.math.BigDecimal recallable = new java.math.BigDecimal("100.00");
java.math.BigDecimal unfunded = new java.math.BigDecimal("100.00");


RegistryLine registryLineInstance = new RegistryLine()
    .portfolioId(portfolioId)
    .instrumentScope(instrumentScope)
    .instrumentUid(instrumentUid)
    .subHoldingKeys(subHoldingKeys)
    .properties(properties)
    .holdingType(holdingType)
    .holdingTypeName(holdingTypeName)
    .units(units)
    .settledUnits(settledUnits)
    .cost(cost)
    .costPortfolioCcy(costPortfolioCcy)
    .currency(currency)
    .holdingId(holdingId)
    .investorRecordId(investorRecordId)
    .commitmentLineId(commitmentLineId)
    .committed(committed)
    .uncalledCommitment(uncalledCommitment)
    .paidIn(paidIn)
    .returned(returned)
    .recallable(recallable)
    .unfunded(unfunded);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)