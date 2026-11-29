# com.finbourne.sdk.services.lusid.model.ComplianceRulePortfolioResult
classname ComplianceRulePortfolioResult
A rule's result for one portfolio it was assigned to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolio** | [**ComplianceRuleResultPortfolioDetail**](ComplianceRuleResultPortfolioDetail.md) |  | [default to ComplianceRuleResultPortfolioDetail]
**status** | **String** |  | [default to String]
**groupCounts** | [**ComplianceBreakdownGroupCounts**](ComplianceBreakdownGroupCounts.md) |  | [default to ComplianceBreakdownGroupCounts]
**groupIds** | **List&lt;Integer&gt;** |  | [default to List<Integer>]

```java
import com.finbourne.sdk.services.lusid.model.ComplianceRulePortfolioResult;
import java.util.*;
import java.lang.System;
import java.net.URI;

ComplianceRuleResultPortfolioDetail portfolio = new ComplianceRuleResultPortfolioDetail();
String status = "example status";
ComplianceBreakdownGroupCounts groupCounts = new ComplianceBreakdownGroupCounts();
List<Integer> groupIds = new List<Integer>();


ComplianceRulePortfolioResult complianceRulePortfolioResultInstance = new ComplianceRulePortfolioResult()
    .portfolio(portfolio)
    .status(status)
    .groupCounts(groupCounts)
    .groupIds(groupIds);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)