# com.finbourne.sdk.services.lusid.model.CreatePortfolioDetails
classname CreatePortfolioDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**corporateActionSourceId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**taxLotSelectionCostBasis** | **String** | The cost figure that cost-referencing accounting methods evaluate when selecting tax lots for a disposal. This can be: Cost or AmortisedCost. If not supplied, the portfolio&#39;s current value is left unchanged; supply Default to reset it. A reset or never-configured basis reads back as absent. Available values: Default, Cost, AmortisedCost. | [optional] [default to String]
**fractionalUnitsTrueUpConfiguration** | [**FractionalUnitsTrueUpConfiguration**](FractionalUnitsTrueUpConfiguration.md) |  | [optional] [default to FractionalUnitsTrueUpConfiguration]
**holdingsFungibility** | **String** | Whether the portfolio&#39;s holdings are fungible across the currencies of a currency group. This can be: Default or Enabled. If not supplied, the portfolio&#39;s current value is left unchanged; supply Default to reset it. A reset or never-configured flag reads back as absent. Available values: Default, Enabled. | [optional] [default to String]
**chargeableGainsRegime** | **String** | The chargeable gains regime the portfolio is elected into. This can be: Default or UkChargeableGains. If not supplied, the portfolio&#39;s current value is left unchanged; supply Default to reset it. A reset or never-configured regime reads back as absent. Available values: Default, UkChargeableGains. | [optional] [default to String]
**lossDeferralRegime** | **String** | The loss deferral regime the portfolio is elected into. This can be: Default or UsWashSales. If not supplied, the portfolio&#39;s current value is left unchanged; supply Default to reset it. A reset or never-configured regime reads back as absent. Available values: Default, UsWashSales. | [optional] [default to String]
**amortisationHorizon** | [**AmortisationHorizon**](AmortisationHorizon.md) |  | [optional] [default to AmortisationHorizon]
**amortisationRecognitionSchedule** | [**AmortisationRecognitionSchedule**](AmortisationRecognitionSchedule.md) |  | [optional] [default to AmortisationRecognitionSchedule]
**whtParameters** | [**WhtParameters**](WhtParameters.md) |  | [optional] [default to WhtParameters]
**timeZoneConventions** | [**PortfolioTimeZoneConventions**](PortfolioTimeZoneConventions.md) |  | [optional] [default to PortfolioTimeZoneConventions]

```java
import com.finbourne.sdk.services.lusid.model.CreatePortfolioDetails;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId corporateActionSourceId = new ResourceId();
@javax.annotation.Nullable String taxLotSelectionCostBasis = "example taxLotSelectionCostBasis";
FractionalUnitsTrueUpConfiguration fractionalUnitsTrueUpConfiguration = new FractionalUnitsTrueUpConfiguration();
@javax.annotation.Nullable String holdingsFungibility = "example holdingsFungibility";
@javax.annotation.Nullable String chargeableGainsRegime = "example chargeableGainsRegime";
@javax.annotation.Nullable String lossDeferralRegime = "example lossDeferralRegime";
AmortisationHorizon amortisationHorizon = new AmortisationHorizon();
AmortisationRecognitionSchedule amortisationRecognitionSchedule = new AmortisationRecognitionSchedule();
WhtParameters whtParameters = new WhtParameters();
PortfolioTimeZoneConventions timeZoneConventions = new PortfolioTimeZoneConventions();


CreatePortfolioDetails createPortfolioDetailsInstance = new CreatePortfolioDetails()
    .corporateActionSourceId(corporateActionSourceId)
    .taxLotSelectionCostBasis(taxLotSelectionCostBasis)
    .fractionalUnitsTrueUpConfiguration(fractionalUnitsTrueUpConfiguration)
    .holdingsFungibility(holdingsFungibility)
    .chargeableGainsRegime(chargeableGainsRegime)
    .lossDeferralRegime(lossDeferralRegime)
    .amortisationHorizon(amortisationHorizon)
    .amortisationRecognitionSchedule(amortisationRecognitionSchedule)
    .whtParameters(whtParameters)
    .timeZoneConventions(timeZoneConventions);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)