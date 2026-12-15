# com.finbourne.sdk.services.lusid.model.NextPeriodApportionmentNode
classname NextPeriodApportionmentNode
The factors for the fund, or for one allocation group within it, under its apportionment method.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allocationGroupCode** | **String** | The allocation group the factors split within. Absent for the fund&#39;s own factors. | [optional] [default to String]
**apportionmentMethod** | **String** | The property key of the apportionment method the factors were calculated by. The fund&#39;s own factors are always prior NAV plus dealing. | [default to String]
**members** | [**List&lt;NextPeriodApportionmentMember&gt;**](NextPeriodApportionmentMember.md) | Each share class&#39;s factor, with the opening NAV and dealing it comes from where the method splits by them. | [default to List<NextPeriodApportionmentMember>]

```java
import com.finbourne.sdk.services.lusid.model.NextPeriodApportionmentNode;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String allocationGroupCode = "example allocationGroupCode";
String apportionmentMethod = "example apportionmentMethod";
List<NextPeriodApportionmentMember> members = new List<NextPeriodApportionmentMember>();


NextPeriodApportionmentNode nextPeriodApportionmentNodeInstance = new NextPeriodApportionmentNode()
    .allocationGroupCode(allocationGroupCode)
    .apportionmentMethod(apportionmentMethod)
    .members(members);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)