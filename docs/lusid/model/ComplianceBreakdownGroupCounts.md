# com.finbourne.sdk.services.lusid.model.ComplianceBreakdownGroupCounts
classname ComplianceBreakdownGroupCounts
The number of a rule's breakdown groups measured on a portfolio, by status.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**passed** | **Integer** |  | [default to Integer]
**warning** | **Integer** |  | [default to Integer]
**failed** | **Integer** |  | [default to Integer]
**missingData** | **Integer** |  | [default to Integer]

```java
import com.finbourne.sdk.services.lusid.model.ComplianceBreakdownGroupCounts;
import java.util.*;
import java.lang.System;
import java.net.URI;

Integer passed = new Integer("100.00");
Integer warning = new Integer("100.00");
Integer failed = new Integer("100.00");
Integer missingData = new Integer("100.00");


ComplianceBreakdownGroupCounts complianceBreakdownGroupCountsInstance = new ComplianceBreakdownGroupCounts()
    .passed(passed)
    .warning(warning)
    .failed(failed)
    .missingData(missingData);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)