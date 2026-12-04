# com.finbourne.sdk.services.lusid.model.CloseComplianceBreachesV3Response
classname CloseComplianceBreachesV3Response
The outcome of closing several compliance breaches: those closed, including any already closed, and those that  could not be closed with the reason.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**values** | [**List&lt;ComplianceBreachV3Response&gt;**](ComplianceBreachV3Response.md) |  | [default to List<ComplianceBreachV3Response>]
**failed** | [**Map&lt;String, ErrorDetail&gt;**](ErrorDetail.md) |  | [default to Map<String, ErrorDetail>]

```java
import com.finbourne.sdk.services.lusid.model.CloseComplianceBreachesV3Response;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<ComplianceBreachV3Response> values = new List<ComplianceBreachV3Response>();
Map<String, ErrorDetail> failed = new Map<String, ErrorDetail>();


CloseComplianceBreachesV3Response closeComplianceBreachesV3ResponseInstance = new CloseComplianceBreachesV3Response()
    .values(values)
    .failed(failed);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)