# com.finbourne.sdk.services.lusid.model.TransactionTypeCalculation
classname TransactionTypeCalculation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **String** | The type of calculation to perform | [default to String]
**side** | **String** | The side to which the calculation is applied. For a PriceComponents calculation, the optional gross side: the residual is that side&#39;s amount less the total of the price components. Omit it when the type has no residual, such as a distribution. | [optional] [default to String]
**formula** | **String** | The formula used to derive the total consideration amount when it is not provided on the transaction | [optional] [default to String]
**transactionFeeId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**transactionFeeCapitalisation** | [**TransactionFeeCapitalisation**](TransactionFeeCapitalisation.md) |  | [optional] [default to TransactionFeeCapitalisation]
**units** | **String** | The units the per-unit price component rates are multiplied by. Only valid on PriceComponents calculations. Available values: Transaction (the transaction&#39;s units, the default) or UnitsInIssue (the share class&#39;s units in issue at the valuation point). Available values: Transaction, UnitsInIssue. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.TransactionTypeCalculation;
import java.util.*;
import java.lang.System;
import java.net.URI;

String type = "example type";
@javax.annotation.Nullable String side = "example side";
@javax.annotation.Nullable String formula = "example formula";
ResourceId transactionFeeId = new ResourceId();
TransactionFeeCapitalisation transactionFeeCapitalisation = new TransactionFeeCapitalisation();
@javax.annotation.Nullable String units = "example units";


TransactionTypeCalculation transactionTypeCalculationInstance = new TransactionTypeCalculation()
    .type(type)
    .side(side)
    .formula(formula)
    .transactionFeeId(transactionFeeId)
    .transactionFeeCapitalisation(transactionFeeCapitalisation)
    .units(units);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)