# com.finbourne.sdk.services.lusid.model.NextPeriodApportionment
classname NextPeriodApportionment
The latest apportionment factors recalculated against a final valuation point, for the period after it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | **Integer** | The version of the factors. Each recalculation against the valuation point adds a version; earlier ones are kept. | [default to Integer]
**calculatedAsAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt the factors were recalculated at. | [default to OffsetDateTime]
**nodes** | [**List&lt;NextPeriodApportionmentNode&gt;**](NextPeriodApportionmentNode.md) | The factors for the fund, and for each allocation group the fund apportions within. | [default to List<NextPeriodApportionmentNode>]

```java
import com.finbourne.sdk.services.lusid.model.NextPeriodApportionment;
import java.util.*;
import java.lang.System;
import java.net.URI;

Integer version = new Integer("100.00");
OffsetDateTime calculatedAsAt = OffsetDateTime.now();
List<NextPeriodApportionmentNode> nodes = new List<NextPeriodApportionmentNode>();


NextPeriodApportionment nextPeriodApportionmentInstance = new NextPeriodApportionment()
    .version(version)
    .calculatedAsAt(calculatedAsAt)
    .nodes(nodes);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)