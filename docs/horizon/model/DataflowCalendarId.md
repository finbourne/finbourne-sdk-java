# com.finbourne.sdk.services.horizon.model.DataflowCalendarId
classname DataflowCalendarId
A LUSID calendar reference (scope + code) declared on a dataflow instance via Finbourne.Horizon.Integrations.Web.Dto.Integrations.IntegrationDataflow.DataflowInstanceDetails.Calendars. These are consulted by processors that opt into business-day awareness — the IngestProcessor's `skipOnNonBusinessDay` gate and `{{DATE:RULE:format}}` token resolution (e.g. a `start_date` of `{{DATE:LAST_BD_PRIOR_MONTH:yyyy-MM-dd}}`) — so business-day rules skip weekends AND holidays from the named calendars. Also declared at instance level as `calendars` on the shared instance contract, so the identifier validation lives on the record itself.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | **String** |  | [default to String]
**code** | **String** |  | [default to String]

```java
import com.finbourne.sdk.services.horizon.model.DataflowCalendarId;
import java.util.*;
import java.lang.System;
import java.net.URI;

String scope = "example scope";
String code = "example code";


DataflowCalendarId dataflowCalendarIdInstance = new DataflowCalendarId()
    .scope(scope)
    .code(code);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)