# com.finbourne.sdk.services.lusid.model.CreateCompositePortfolioRequest
classname CreateCompositePortfolioRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**displayName** | **String** | The name of the composite portfolio. | [default to String]
**description** | **String** | A description for the composite portfolio. | [optional] [default to String]
**code** | **String** | The code of the composite portfolio. Together with the scope this uniquely identifies the composite portfolio. | [default to String]
**constituents** | [**List&lt;CompositePortfolioConstituentRequest&gt;**](CompositePortfolioConstituentRequest.md) | The portfolios that the composite portfolio composes. At least one is required. Each constituent contributes its whole history. | [default to List<CompositePortfolioConstituentRequest>]
**created** | [**OffsetDateTime**](OffsetDateTime.md) | The original creation date. Defaults to the earliest creation date of the constituents if not specified, because the composite portfolio cannot exist before the first of the portfolios it composes. A constituent created later contributes from its own creation date. | [optional] [default to OffsetDateTime]
**enablementDate** | [**OffsetDateTime**](OffsetDateTime.md) | The effective datetime from which instrument events and corporate actions are generated and applied to the composite portfolio. Transactions contribute to holdings, valuations and other computed results from the portfolio&#39;s creation date whatever the enablement date. Defaults to the portfolio&#39;s creation date if not specified. | [optional] [default to OffsetDateTime]
**baseCurrency** | **String** | The base currency of the composite portfolio. Every constituent must have the same base currency. | [default to String]
**accountingMethod** | **String** | Determines the accounting treatment given to the composite portfolio&#39;s tax lots. Default value: AverageCost. Available values: Default, AverageCost, FirstInFirstOut, LastInFirstOut, HighestCostFirst, LowestCostFirst, ProRateByUnits, ProRateByCost, ProRateByCostPortfolioCurrency, IntraDayThenFirstInFirstOut, LongTermHighestCostFirst, LongTermHighestCostFirstPortfolioCurrency, HighestCostFirstPortfolioCurrency, LowestCostFirstPortfolioCurrency, MaximumLossMinimumGain, MaximumLossMinimumGainPortfolioCurrency. | [optional] [default to String]
**subHoldingKeys** | **List&lt;String&gt;** | A set of unique transaction properties to group the composite portfolio&#39;s holdings by, perhaps for strategy tagging. Each property must be from the &#39;Transaction&#39; domain and identified by a key in the format {domain}/{scope}/{code}, for example &#39;Transaction/strategies/quantsignal&#39;. See https://support.lusid.com/docs/how-do-i-register-sub-holding-keys-shks-with-a-portfolio for more information. | [optional] [default to List<String>]
**properties** | [**Map&lt;String, Property&gt;**](Property.md) | Properties to add to the composite portfolio. Each property must be from the &#39;Portfolio&#39; domain. | [optional] [default to Map<String, Property>]
**amortisationMethod** | **String** | The amortisation method used by the portfolio for the calculation. Available values: NoAmortisation, StraightLine, EffectiveYield, StraightLineSettlementDate, EffectiveYieldSettlementDate. | [optional] [default to String]
**cashGainLossCalculationDate** | **String** | The option when the Cash Gain Loss to be calulated. Default value: SettlementDate. Available values: Default, SettlementDate, TransactionDate. | [optional] [default to String]
**amortisationRuleSetId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**instrumentEventConfiguration** | [**InstrumentEventConfiguration**](InstrumentEventConfiguration.md) |  | [optional] [default to InstrumentEventConfiguration]
**transactionExclusionFilter** | **String** | A filter expression that identifies transactions to exclude when building the transaction portfolio&#39;s transactions and holdings. Transactions matching this filter are flagged as excluded. | [optional] [default to String]
**taxLotSelectionCostBasis** | **String** | The cost figure that cost-referencing accounting methods evaluate when selecting tax lots for a disposal. This can be: Cost or AmortisedCost. Defaults to Cost if not specified. Supply Default to explicitly reset it; a reset or never-configured basis reads back as absent. Available values: Default, Cost, AmortisedCost. | [optional] [default to String]
**fractionalUnitsTrueUpConfiguration** | [**FractionalUnitsTrueUpConfiguration**](FractionalUnitsTrueUpConfiguration.md) |  | [optional] [default to FractionalUnitsTrueUpConfiguration]
**holdingsFungibility** | **String** | Whether the portfolio&#39;s holdings are fungible across the currencies of a currency group. This can be: Default or Enabled. Defaults to Default if not specified, which currently means holdings fungibility is not applied. Supply Default to explicitly reset it; a reset or never-configured flag reads back as absent. Available values: Default, Enabled. | [optional] [default to String]
**timeZoneConventions** | [**PortfolioTimeZoneConventions**](PortfolioTimeZoneConventions.md) |  | [optional] [default to PortfolioTimeZoneConventions]

```java
import com.finbourne.sdk.services.lusid.model.CreateCompositePortfolioRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String displayName = "example displayName";
@javax.annotation.Nullable String description = "example description";
String code = "example code";
List<CompositePortfolioConstituentRequest> constituents = new List<CompositePortfolioConstituentRequest>();
@javax.annotation.Nullable OffsetDateTime created = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime enablementDate = OffsetDateTime.now();
String baseCurrency = "example baseCurrency";
@javax.annotation.Nullable String accountingMethod = "example accountingMethod";
@javax.annotation.Nullable List<String> subHoldingKeys = new List<String>();
@javax.annotation.Nullable Map<String, Property> properties = new Map<String, Property>();
@javax.annotation.Nullable String amortisationMethod = "example amortisationMethod";
@javax.annotation.Nullable String cashGainLossCalculationDate = "example cashGainLossCalculationDate";
ResourceId amortisationRuleSetId = new ResourceId();
InstrumentEventConfiguration instrumentEventConfiguration = new InstrumentEventConfiguration();
@javax.annotation.Nullable String transactionExclusionFilter = "example transactionExclusionFilter";
@javax.annotation.Nullable String taxLotSelectionCostBasis = "example taxLotSelectionCostBasis";
FractionalUnitsTrueUpConfiguration fractionalUnitsTrueUpConfiguration = new FractionalUnitsTrueUpConfiguration();
@javax.annotation.Nullable String holdingsFungibility = "example holdingsFungibility";
PortfolioTimeZoneConventions timeZoneConventions = new PortfolioTimeZoneConventions();


CreateCompositePortfolioRequest createCompositePortfolioRequestInstance = new CreateCompositePortfolioRequest()
    .displayName(displayName)
    .description(description)
    .code(code)
    .constituents(constituents)
    .created(created)
    .enablementDate(enablementDate)
    .baseCurrency(baseCurrency)
    .accountingMethod(accountingMethod)
    .subHoldingKeys(subHoldingKeys)
    .properties(properties)
    .amortisationMethod(amortisationMethod)
    .cashGainLossCalculationDate(cashGainLossCalculationDate)
    .amortisationRuleSetId(amortisationRuleSetId)
    .instrumentEventConfiguration(instrumentEventConfiguration)
    .transactionExclusionFilter(transactionExclusionFilter)
    .taxLotSelectionCostBasis(taxLotSelectionCostBasis)
    .fractionalUnitsTrueUpConfiguration(fractionalUnitsTrueUpConfiguration)
    .holdingsFungibility(holdingsFungibility)
    .timeZoneConventions(timeZoneConventions);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)