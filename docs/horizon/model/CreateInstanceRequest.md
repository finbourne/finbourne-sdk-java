# com.finbourne.sdk.services.horizon.model.CreateInstanceRequest
classname CreateInstanceRequest
A request to add a new instance to an integration.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instanceOptionalProps** | [**Map&lt;String, LusidPropertyDefinitionOverridesByType&gt;**](LusidPropertyDefinitionOverridesByType.md) |  | [optional] [default to Map<String, LusidPropertyDefinitionOverridesByType>]
**integrationType** | **String** |  | [default to String]
**name** | **String** |  | [default to String]
**description** | **String** |  | [default to String]
**enabled** | **Boolean** |  | [default to Boolean]
**triggers** | [**List&lt;Trigger&gt;**](Trigger.md) |  | [default to List<Trigger>]
**details** | **Object** | Base DTO type of an integration configuration specific to the integration type.              N.B. ASP.NET Core model validation is normally applied automatically when [ApiController] is added to a controller, however it doesn&#39;t work here with the polymorphic integration subtypes of this class (see https://github.com/dotnet/aspnetcore/issues/27882). The workaround here is to implement the IValidatableObject interface and each subtype must call Validate() or ValidateContents() on its properties (the validation is not recursive).  Located in Horizon.Integrations.Web so both specific integration projects and Horizon.WebApi can reference it. | [default to Object]
**postProcessTasks** | [**List&lt;PostProcessTask&gt;**](PostProcessTask.md) | Post-process tasks for the instance. On update the stored tasks are replaced by this set when it is present, an empty set clears them, and omitting the field leaves them unchanged. | [optional] [default to List<PostProcessTask>]
**alertRules** | [**List&lt;AlertRule&gt;**](AlertRule.md) | Alert rules for the instance. On update the stored rules are replaced by this set when it is present, an empty set clears them, and omitting the field leaves them unchanged. | [optional] [default to List<AlertRule>]
**calendars** | [**List&lt;DataflowCalendarId&gt;**](DataflowCalendarId.md) | LUSID business calendars for the instance, consulted by business-day aware alert rules (union semantics). On update the stored set is replaced by this set when it is present, an empty set clears it, and omitting the field leaves it unchanged. | [optional] [default to List<DataflowCalendarId>]

```java
import com.finbourne.sdk.services.horizon.model.CreateInstanceRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable Map<String, LusidPropertyDefinitionOverridesByType> instanceOptionalProps = new Map<String, LusidPropertyDefinitionOverridesByType>();
String integrationType = "example integrationType";
String name = "example name";
String description = "example description";
Boolean enabled = true;
List<Trigger> triggers = new List<Trigger>();
Object @javax.annotation.Nullable List<PostProcessTask> postProcessTasks = new List<PostProcessTask>();
@javax.annotation.Nullable List<AlertRule> alertRules = new List<AlertRule>();
@javax.annotation.Nullable List<DataflowCalendarId> calendars = new List<DataflowCalendarId>();


CreateInstanceRequest createInstanceRequestInstance = new CreateInstanceRequest()
    .instanceOptionalProps(instanceOptionalProps)
    .integrationType(integrationType)
    .name(name)
    .description(description)
    .enabled(enabled)
    .triggers(triggers)
    .details(details)
    .postProcessTasks(postProcessTasks)
    .alertRules(alertRules)
    .calendars(calendars);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)