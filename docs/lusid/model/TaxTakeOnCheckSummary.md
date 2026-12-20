# com.finbourne.sdk.services.lusid.model.TaxTakeOnCheckSummary
classname TaxTakeOnCheckSummary
The number of take-on reconciliation checks by status.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **Integer** | The number of checks. | [optional] [default to Integer]
**passed** | **Integer** | The number of checks whose two sides agree within tolerance. | [optional] [default to Integer]
**failed** | **Integer** | The number of checks whose two sides differ by more than the tolerance. | [optional] [default to Integer]
**notApplicable** | **Integer** | The number of checks that have nothing to compare, for example the indexation date of a record loaded without one. | [optional] [default to Integer]
**allPassing** | **Boolean** | True when there is at least one passing check and no failing check. | [optional] [default to Boolean]

```java
import com.finbourne.sdk.services.lusid.model.TaxTakeOnCheckSummary;
import java.util.*;
import java.lang.System;
import java.net.URI;

Integer total = new Integer("100.00");
Integer passed = new Integer("100.00");
Integer failed = new Integer("100.00");
Integer notApplicable = new Integer("100.00");
Boolean allPassing = true;


TaxTakeOnCheckSummary taxTakeOnCheckSummaryInstance = new TaxTakeOnCheckSummary()
    .total(total)
    .passed(passed)
    .failed(failed)
    .notApplicable(notApplicable)
    .allPassing(allPassing);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)