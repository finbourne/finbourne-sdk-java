# com.finbourne.sdk.services.lusid.model.FeeCalculationDetails
classname FeeCalculationDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**holdings** | [**List&lt;FeeHoldingContribution&gt;**](FeeHoldingContribution.md) | The holdings the calculation base selected, with what each contributed to it. Empty when nothing matched. | [default to List<FeeHoldingContribution>]
**warnings** | **List&lt;String&gt;** | Warnings raised while resolving the calculation base, such as a filter that matched no holdings or an instrument with no notional exposure, each of which resolved to zero rather than failing. | [default to List<String>]

```java
import com.finbourne.sdk.services.lusid.model.FeeCalculationDetails;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<FeeHoldingContribution> holdings = new List<FeeHoldingContribution>();
List<String> warnings = new List<String>();


FeeCalculationDetails feeCalculationDetailsInstance = new FeeCalculationDetails()
    .holdings(holdings)
    .warnings(warnings);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)