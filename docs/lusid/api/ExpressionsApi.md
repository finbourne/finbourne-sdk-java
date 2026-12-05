# ExpressionsApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**validateExpression**](ExpressionsApi.md#validateExpression) | **POST** /api/api/expressions/$validate | [EXPERIMENTAL] ValidateExpression: ValidateExpression |



## validateExpression

> ValidateExpressionResponse validateExpression(validateExpressionRequest)

[EXPERIMENTAL] ValidateExpression: ValidateExpression

Check whether an expression is valid as a filter, derived property formula, reconciliation rule, data quality  rule or custom data model condition, without saving anything. The expression is evaluated against either an  entity type or a relational dataset definition, and goes through the same checks as saving it in that usage.                An invalid expression returns a 200 with isValid false and the errors found, rather than a 400. A 400 means  the request itself is not valid, and a 404 that a dataset, custom entity type or custom data model it names  does not exist or cannot be read, or that the custom data model is not for the entity type.                For validateAs ReconciliationRule, entityType is a reconciliation type rather than a LUSID domain: Holding,  CashHolding, Valuation, InputTransaction, OutputTransaction, SettlementActivity, Instrument, LegalEntity,  Portfolio or Person, or a custom entity type named with a &#39;~&#39; prefix.                For validateAs CustomDataModelCondition, customDataModelId also checks the condition against the allowed and  required keys of that model and its parents. Without it only the grammar, the entity type and the Boolean  result are checked, so a condition reported valid may still be rejected when saved to a particular model.                expectedValueType and resolvedValueType are one of String, Decimal, DateTime, Boolean, StringList,  DecimalList, DateTimeList or BooleanList. Filter, DataQualityRule and CustomDataModelCondition expressions must  resolve to Boolean.

### Example

```java
import com.finbourne.sdk.services.lusid.model.*;
import com.finbourne.sdk.services.lusid.api.ExpressionsApi;
import com.finbourne.sdk.core.config.ApiConfigurationException;
import com.finbourne.sdk.extensions.ApiFactoryBuilder;
import com.finbourne.sdk.core.auth.FinbourneTokenException;

import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.io.UnsupportedEncodingException;

public class ExpressionsApiExample {

    public static void main(String[] args) throws FileNotFoundException, UnsupportedEncodingException, ApiConfigurationException, FinbourneTokenException {
        
        // uncomment the below to use configuration overrides
        // ConfigurationOptions opts = new ConfigurationOptions();
        // opts.setTotalTimeoutMs(2000);
        
        // uncomment the below to use an api factory with overrides
        ApiFactory apiFactory = new ApiFactoryBuilder().build();
        
        ExpressionsApi apiInstance = apiFactory.build(ExpressionsApi.class);
        ValidateExpressionRequest validateExpressionRequest = new ValidateExpressionRequest(); // ValidateExpressionRequest | The expression to validate and the usage to validate it as.
        try {
            // uncomment the below to set overrides at the request level
            // ValidateExpressionResponse result = apiInstance.validateExpression(validateExpressionRequest).execute(opts);

            ValidateExpressionResponse result = apiInstance.validateExpression(validateExpressionRequest).execute();
            System.out.println(result.toJson());
        } catch (ApiException e) {
            System.err.println("Exception when calling ExpressionsApi#validateExpression");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```
### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **validateExpressionRequest** | [**ValidateExpressionRequest**](../model/ValidateExpressionRequest.md)| The expression to validate and the usage to validate it as. | |

### Return type

[**ValidateExpressionResponse**](../model/ValidateExpressionResponse.md)


### HTTP request headers

- **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Whether the expression is valid, the value type it resolves to and any errors found. |  -  |
| **400** | The details of the input related failure |  -  |
| **404** | A relational dataset definition, custom entity type or custom data model named in the request does not exist or cannot be read, or the custom data model is not for the entity type. |  -  |
| **0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)
