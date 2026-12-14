# com.finbourne.sdk.services.horizon.model.IntegrationAlertResponse
classname IntegrationAlertResponse
An alert raised by a monitoring rule on an integration instance, with the actions taken on it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **Long** |  | [default to Long]
**instanceId** | **String** |  | [default to String]
**instanceName** | **String** |  | [default to String]
**integrationType** | **String** |  | [default to String]
**ruleType** | **String** |  | [default to String]
**severity** | **String** |  | [default to String]
**severityLevel** | **Integer** |  | [default to Integer]
**state** | **String** |  | [default to String]
**alertKey** | **String** |  | [default to String]
**runId** | **String** |  | [optional] [default to String]
**firstDetectedAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [default to OffsetDateTime]
**lastDetectedAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [default to OffsetDateTime]
**details** | **Map&lt;String, String&gt;** |  | [default to Map<String, String>]
**resolvedAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**resolutionReason** | **String** |  | [optional] [default to String]
**acknowledgement** | [**AlertActionResponse**](AlertActionResponse.md) |  | [optional] [default to AlertActionResponse]
**snooze** | [**AlertSnoozeResponse**](AlertSnoozeResponse.md) |  | [optional] [default to AlertSnoozeResponse]
**dismissal** | [**AlertActionResponse**](AlertActionResponse.md) |  | [optional] [default to AlertActionResponse]

```java
import com.finbourne.sdk.services.horizon.model.IntegrationAlertResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

Long id = new Long("100.00");
String instanceId = "example instanceId";
String instanceName = "example instanceName";
String integrationType = "example integrationType";
String ruleType = "example ruleType";
String severity = "example severity";
Integer severityLevel = new Integer("100.00");
String state = "example state";
String alertKey = "example alertKey";
@javax.annotation.Nullable String runId = "example runId";
OffsetDateTime firstDetectedAt = OffsetDateTime.now();
OffsetDateTime lastDetectedAt = OffsetDateTime.now();
Map<String, String> details = new Map<String, String>();
@javax.annotation.Nullable OffsetDateTime resolvedAt = OffsetDateTime.now();
@javax.annotation.Nullable String resolutionReason = "example resolutionReason";
AlertActionResponse acknowledgement = new AlertActionResponse();
AlertSnoozeResponse snooze = new AlertSnoozeResponse();
AlertActionResponse dismissal = new AlertActionResponse();


IntegrationAlertResponse integrationAlertResponseInstance = new IntegrationAlertResponse()
    .id(id)
    .instanceId(instanceId)
    .instanceName(instanceName)
    .integrationType(integrationType)
    .ruleType(ruleType)
    .severity(severity)
    .severityLevel(severityLevel)
    .state(state)
    .alertKey(alertKey)
    .runId(runId)
    .firstDetectedAt(firstDetectedAt)
    .lastDetectedAt(lastDetectedAt)
    .details(details)
    .resolvedAt(resolvedAt)
    .resolutionReason(resolutionReason)
    .acknowledgement(acknowledgement)
    .snooze(snooze)
    .dismissal(dismissal);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)