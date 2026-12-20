# com.finbourne.sdk.services.lusid.model.RecResult
classname RecResult
An individual reconciliation result — the aggregate result for a set of core rule values within a  rec type, with its type/status, review and exception axes, rule values and item-level detail.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **String** | The id of the result within its instance: its rec type, result type and result number, e.g. &#39;Holding-break-3&#39;. Unique within the instance, and kept across its runs for as long as the result keeps its result type. | [default to String]
**resultNumber** | **Integer** | The result&#39;s number within its result type. Kept across runs while the result keeps its type; never reused once assigned. | [default to Integer]
**firstRunSeen** | **Integer** | The run in which the result was first assigned its id. | [default to Integer]
**asAtFirstSeen** | [**OffsetDateTime**](OffsetDateTime.md) | The runAsAt of the run in which the result first appeared in its instance, the run numbered firstRunSeen. Written once: re-runs leave it unchanged. | [default to OffsetDateTime]
**recType** | **String** | The type of rec that the result belongs to (e.g. Holding). Available values: Holding, CashHolding, Valuation, InputTransaction, OutputTransaction, SettlementActivity, External, Instrument, LegalEntity, Portfolio, CustomEntity, Person. | [default to String]
**externalRecTypeName** | **String** | The client&#39;s name for an External rec type, as stamped from the matching ruleset&#39;s externalRecType when the run executed. Null for native rec types. Filterable. | [optional] [default to String]
**customEntityType** | **String** | The name of the custom entity type, which starts with ~. Set when the rec type is CustomEntity and null for every other rec type. Filterable. | [optional] [default to String]
**instanceId** | [**RecInstanceId**](RecInstanceId.md) |  | [default to RecInstanceId]
**asAtInstantiated** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt datetime at which the instance was first created. | [default to OffsetDateTime]
**recDefinitionId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**recDefinitionDisplayName** | **String** | The display name of the rec definition the rec was instantiated for, as it stood as-at instantiation. Not re-synchronised if the definition is later renamed. | [default to String]
**runNumber** | **Integer** | The run number within the instance. Increments with each re-run. | [default to Integer]
**runAsAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt datetime at which the run happened. | [default to OffsetDateTime]
**datesReconciled** | [**RecDatesReconciled**](RecDatesReconciled.md) |  | [default to RecDatesReconciled]
**resultType** | **String** | The type of result. Exceptions: PartialMatch, PartialCross, Break. Non-exceptions: Match, Cross. Available values: Match, Cross, PartialMatch, PartialCross, Break. | [default to String]
**resultCardinality** | **String** | The item cardinality of the result, read left to right (e.g. OneToOne, ManyToNone). Available values: OneToOne, OneToMany, ManyToOne, ManyToMany, OneToNone, ManyToNone, NoneToOne, NoneToMany, NoneToNone. | [default to String]
**resultLifeCycle** | **String** | The run-over-run change in the result, evaluated each run against the prior run. Available values: New, Unchanged, Changed, Cleared. | [default to String]
**exception** | [**RecResultException**](RecResultException.md) |  | [optional] [default to RecResultException]
**review** | [**RecResultReview**](RecResultReview.md) |  | [default to RecResultReview]
**coreRules** | [**List&lt;CoreRuleValues&gt;**](CoreRuleValues.md) | The core matching rules and the values that pin this result to its reconciled position. | [default to List<CoreRuleValues>]
**aggregateRules** | [**List&lt;AggregateRuleValues&gt;**](AggregateRuleValues.md) | The aggregate matching rules and their measured values. | [default to List<AggregateRuleValues>]
**supplementalAttributes** | [**List&lt;SupplementalAttributeValues&gt;**](SupplementalAttributeValues.md) | Additional attribute values carried on the result for context. Do not contribute to matching or the result id. | [default to List<SupplementalAttributeValues>]
**items** | [**RecResultItemDetails**](RecResultItemDetails.md) |  | [default to RecResultItemDetails]
**linkedResults** | [**List&lt;RecLinkedResult&gt;**](RecLinkedResult.md) | Results of other rec types whose items share an identifier with this result&#39;s items, established by the linking pass of the instance named in linkedInInstance over that instance&#39;s own results and the open exceptions it had adopted from earlier instances. Only exceptions link, and only to exceptions; symmetric. The same pair may appear once per instance that linked it. Set at the end of each run, so empty until then. | [default to List<RecLinkedResult>]
**comments** | [**List&lt;RecUserComment&gt;**](RecUserComment.md) | User-authored comments attached to the result. Carried forward across runs. | [default to List<RecUserComment>]
**streak** | [**RecResultStreak**](RecResultStreak.md) |  | [optional] [default to RecResultStreak]
**properties** | [**Map&lt;String, PerpetualProperty&gt;**](PerpetualProperty.md) | Properties in the RecResult domain. Filterable and sortable. Always includes the properties the matching ruleset populates, with a null value where the result holds none yet. | [optional] [default to Map<String, PerpetualProperty>]
**assignedUser** | **String** | The LUSID user id assigned to the result. | [optional] [default to String]
**assignedRole** | **String** | The LUSID IAM role id assigned to the result. | [optional] [default to String]
**currentUserCapabilities** | [**Map&lt;String, RecCapability&gt;**](RecCapability.md) | The review operations that the calling user can try on the result, keyed by name: provideReviewDecision, assign and annotate. Every key is always present. Evaluated for the calling user at the asAt of the response, so it cannot be filtered or sorted on. A batch response uses the latest asAt. The endpoint for each operation checks its gates again. | [default to Map<String, RecCapability>]
**href** | [**URI**](URI.md) | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] [default to URI]
**version** | [**Version**](Version.md) |  | [optional] [default to Version]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.sdk.services.lusid.model.RecResult;
import java.util.*;
import java.lang.System;
import java.net.URI;

String id = "example id";
Integer resultNumber = new Integer("100.00");
Integer firstRunSeen = new Integer("100.00");
OffsetDateTime asAtFirstSeen = OffsetDateTime.now();
String recType = "example recType";
@javax.annotation.Nullable String externalRecTypeName = "example externalRecTypeName";
@javax.annotation.Nullable String customEntityType = "example customEntityType";
RecInstanceId instanceId = new RecInstanceId();
OffsetDateTime asAtInstantiated = OffsetDateTime.now();
ResourceId recDefinitionId = new ResourceId();
String recDefinitionDisplayName = "example recDefinitionDisplayName";
Integer runNumber = new Integer("100.00");
OffsetDateTime runAsAt = OffsetDateTime.now();
RecDatesReconciled datesReconciled = new RecDatesReconciled();
String resultType = "example resultType";
String resultCardinality = "example resultCardinality";
String resultLifeCycle = "example resultLifeCycle";
RecResultException exception = new RecResultException();
RecResultReview review = new RecResultReview();
List<CoreRuleValues> coreRules = new List<CoreRuleValues>();
List<AggregateRuleValues> aggregateRules = new List<AggregateRuleValues>();
List<SupplementalAttributeValues> supplementalAttributes = new List<SupplementalAttributeValues>();
RecResultItemDetails items = new RecResultItemDetails();
List<RecLinkedResult> linkedResults = new List<RecLinkedResult>();
List<RecUserComment> comments = new List<RecUserComment>();
RecResultStreak streak = new RecResultStreak();
@javax.annotation.Nullable Map<String, PerpetualProperty> properties = new Map<String, PerpetualProperty>();
@javax.annotation.Nullable String assignedUser = "example assignedUser";
@javax.annotation.Nullable String assignedRole = "example assignedRole";
Map<String, RecCapability> currentUserCapabilities = new Map<String, RecCapability>();
@javax.annotation.Nullable URI href = URI.create("http://example.com/href");
Version version = new Version();
@javax.annotation.Nullable List<Link> links = new List<Link>();


RecResult recResultInstance = new RecResult()
    .id(id)
    .resultNumber(resultNumber)
    .firstRunSeen(firstRunSeen)
    .asAtFirstSeen(asAtFirstSeen)
    .recType(recType)
    .externalRecTypeName(externalRecTypeName)
    .customEntityType(customEntityType)
    .instanceId(instanceId)
    .asAtInstantiated(asAtInstantiated)
    .recDefinitionId(recDefinitionId)
    .recDefinitionDisplayName(recDefinitionDisplayName)
    .runNumber(runNumber)
    .runAsAt(runAsAt)
    .datesReconciled(datesReconciled)
    .resultType(resultType)
    .resultCardinality(resultCardinality)
    .resultLifeCycle(resultLifeCycle)
    .exception(exception)
    .review(review)
    .coreRules(coreRules)
    .aggregateRules(aggregateRules)
    .supplementalAttributes(supplementalAttributes)
    .items(items)
    .linkedResults(linkedResults)
    .comments(comments)
    .streak(streak)
    .properties(properties)
    .assignedUser(assignedUser)
    .assignedRole(assignedRole)
    .currentUserCapabilities(currentUserCapabilities)
    .href(href)
    .version(version)
    .links(links);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)