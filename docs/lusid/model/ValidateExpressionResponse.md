# com.finbourne.sdk.services.lusid.model.ValidateExpressionResponse
classname ValidateExpressionResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**entityType** | **String** | The entity type the expression is evaluated against. For ReconciliationRule this is a reconciliation type: Holding, CashHolding, Valuation, InputTransaction, OutputTransaction, SettlementActivity, Instrument, LegalEntity, Portfolio or Person. A custom entity type is named with a &#39;~&#39; prefix. Exactly one of this and relationalDatasetDefinitionId must be specified. | [optional] [default to String]
**relationalDatasetDefinitionId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**expression** | **String** | The expression to validate. | [optional] [default to String]
**validateAs** | **String** | The kind of formula field to validate the expression as: Filter, DerivedPropertyFormula, ReconciliationRule, DataQualityRule or CustomDataModelCondition. A DerivedPropertyFormula is checked without knowing which property it derives, so a formula that refers back to that property, directly or through other derived properties, is reported valid but rejected when saved. Available values: Filter, DerivedPropertyFormula, ReconciliationRule, DataQualityRule, CustomDataModelCondition. | [optional] [default to String]
**expectedValueType** | **String** | The value type the expression must resolve to: String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList or BooleanList. Filter, DataQualityRule and CustomDataModelCondition only accept Boolean. Available values: String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList, BooleanList. | [optional] [default to String]
**customDataModelId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**isValid** | **Boolean** | Whether the expression is valid for the requested usage. | [optional] [default to Boolean]
**resolvedValueType** | **String** | The value type the expression resolves to, when it is one of String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList or BooleanList. Available values: String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList, BooleanList. | [optional] [default to String]
**errors** | [**List&lt;ExpressionError&gt;**](ExpressionError.md) | The problems found with the expression, each with where in the expression it arose. Empty when the expression is valid. | [optional] [default to List<ExpressionError>]

```java
import com.finbourne.sdk.services.lusid.model.ValidateExpressionResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String entityType = "example entityType";
ResourceId relationalDatasetDefinitionId = new ResourceId();
@javax.annotation.Nullable String expression = "example expression";
@javax.annotation.Nullable String validateAs = "example validateAs";
@javax.annotation.Nullable String expectedValueType = "example expectedValueType";
ResourceId customDataModelId = new ResourceId();
Boolean isValid = true;
@javax.annotation.Nullable String resolvedValueType = "example resolvedValueType";
@javax.annotation.Nullable List<ExpressionError> errors = new List<ExpressionError>();


ValidateExpressionResponse validateExpressionResponseInstance = new ValidateExpressionResponse()
    .entityType(entityType)
    .relationalDatasetDefinitionId(relationalDatasetDefinitionId)
    .expression(expression)
    .validateAs(validateAs)
    .expectedValueType(expectedValueType)
    .customDataModelId(customDataModelId)
    .isValid(isValid)
    .resolvedValueType(resolvedValueType)
    .errors(errors);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)