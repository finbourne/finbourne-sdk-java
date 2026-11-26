# com.finbourne.sdk.services.lusid.model.LoanOptions
classname LoanOptions
Options for loan facilities and their contracts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enhancedRounding** | **Boolean** | If true, loan facility figures are kept at full precision. A principal repayment that pays a contract down to  within its currency&#39;s smallest unit (for example, under a cent) repays it in full: the leftover below that  precision, the contract&#39;s remaining limit and the undrawn commitment are written off, so the position closes  rather than staying open with a fraction of a cent, and a term facility repaid to that precision has its  remaining units and limit booked out. A facility trade&#39;s share of each contract is also computed without  rounding dust. If false, these figures are calculated as before. Defaults to false. | [optional] [default to Boolean]

```java
import com.finbourne.sdk.services.lusid.model.LoanOptions;
import java.util.*;
import java.lang.System;
import java.net.URI;

Boolean enhancedRounding = true;


LoanOptions loanOptionsInstance = new LoanOptions()
    .enhancedRounding(enhancedRounding);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)