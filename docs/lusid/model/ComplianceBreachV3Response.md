# com.finbourne.sdk.services.lusid.model.ComplianceBreachV3Response
classname ComplianceBreachV3Response
A post-trade compliance breach as returned by the API: one episode of a V3 compliance rule breaching for one  portfolio and one group of the rule's grouping, from the instant it was first raised, with every run that has seen it, oldest first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**ruleId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**group** | **String** |  | [optional] [default to String]
**type** | **String** | Available values: Warning, Failure. | [optional] [default to String]
**breachedLimitLevels** | **List&lt;String&gt;** |  | [optional] [default to List<String>]
**status** | **String** | Available values: Open, Resolved, Closed. | [optional] [default to String]
**effectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**runs** | [**List&lt;ComplianceBreachV3RunResponse&gt;**](ComplianceBreachV3RunResponse.md) |  | [optional] [default to List<ComplianceBreachV3RunResponse>]
**closedAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**closeReason** | **String** |  | [optional] [default to String]
**description** | **String** |  | [optional] [default to String]
**workflowTaskDefinitionId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**workflowTaskId** | **String** |  | [optional] [default to String]
**properties** | [**Map&lt;String, PerpetualProperty&gt;**](PerpetualProperty.md) |  | [optional] [default to Map<String, PerpetualProperty>]
**version** | [**Version**](Version.md) |  | [optional] [default to Version]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.sdk.services.lusid.model.ComplianceBreachV3Response;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId id = new ResourceId();
ResourceId ruleId = new ResourceId();
ResourceId portfolioId = new ResourceId();
@javax.annotation.Nullable String group = "example group";
@javax.annotation.Nullable String type = "example type";
@javax.annotation.Nullable List<String> breachedLimitLevels = new List<String>();
@javax.annotation.Nullable String status = "example status";
OffsetDateTime effectiveAt = OffsetDateTime.now();
OffsetDateTime asAt = OffsetDateTime.now();
@javax.annotation.Nullable List<ComplianceBreachV3RunResponse> runs = new List<ComplianceBreachV3RunResponse>();
@javax.annotation.Nullable OffsetDateTime closedAt = OffsetDateTime.now();
@javax.annotation.Nullable String closeReason = "example closeReason";
@javax.annotation.Nullable String description = "example description";
ResourceId workflowTaskDefinitionId = new ResourceId();
@javax.annotation.Nullable String workflowTaskId = "example workflowTaskId";
@javax.annotation.Nullable Map<String, PerpetualProperty> properties = new Map<String, PerpetualProperty>();
Version version = new Version();
@javax.annotation.Nullable List<Link> links = new List<Link>();


ComplianceBreachV3Response complianceBreachV3ResponseInstance = new ComplianceBreachV3Response()
    .id(id)
    .ruleId(ruleId)
    .portfolioId(portfolioId)
    .group(group)
    .type(type)
    .breachedLimitLevels(breachedLimitLevels)
    .status(status)
    .effectiveAt(effectiveAt)
    .asAt(asAt)
    .runs(runs)
    .closedAt(closedAt)
    .closeReason(closeReason)
    .description(description)
    .workflowTaskDefinitionId(workflowTaskDefinitionId)
    .workflowTaskId(workflowTaskId)
    .properties(properties)
    .version(version)
    .links(links);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)