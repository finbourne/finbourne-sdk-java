# com.finbourne.sdk.services.lusid.model.ProcessingGroup
classname ProcessingGroup

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | [**URI**](URI.md) | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] [default to URI]
**id** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**displayName** | **String** | The name of the Processing Group. | [optional] [default to String]
**description** | **String** | A description for the Processing Group. | [optional] [default to String]
**schedule** | [**ProcessingGroupSchedule**](ProcessingGroupSchedule.md) |  | [optional] [default to ProcessingGroupSchedule]
**scheduleLines** | [**List&lt;ProcessingGroupSchedule&gt;**](ProcessingGroupSchedule.md) | The schedule lines of the Processing Group, each with its own effectiveFrom / effectiveAt, dates rule, times of day and NAV production stage. Their NAV points are unioned, and the same instant from two lines counts once, at the more advanced NAV production stage. Give either this or schedule, not both. | [optional] [default to List<ProcessingGroupSchedule>]
**timeZone** | **String** | The IANA time zone (tzdb id, e.g. Europe/London) the times of day of every schedule line are local to. Required when the schedule lines have times of day; without them each date runs at UTC midnight. Defaults to the time zone of schedule when that is given. | [optional] [default to String]
**dateExceptions** | **List&lt;String&gt;** | Local dates (yyyy-MM-dd) in the time zone on which the Processing Group does not run, and, on a group with times of day, local date-times (yyyy-MM-ddTHH:mm) of single NAV points it skips. A date-time must match a scheduled NAV point. Defaults to the date exceptions of schedule when that is given. | [optional] [default to List<String>]
**extraNavPoints** | [**List&lt;ProcessingGroupExtraNavPoint&gt;**](ProcessingGroupExtraNavPoint.md) | One-off NAV points the Processing Group runs at in addition to its schedule lines, e.g. 24 December also at 16:00. Each must not already be scheduled. | [optional] [default to List<ProcessingGroupExtraNavPoint>]
**memberOverrides** | [**List&lt;ProcessingGroupMemberOverride&gt;**](ProcessingGroupMemberOverride.md) | Member-level changes to the NAV points, each for one fund and NAV type at a local date and optional time in the time zone. An Add gives the member an extra NAV point, at which only the members added there are due, and still adds it where a date exception removes the point for everyone. A Remove leaves the member out at that point, or at every point on the local date when no time is given. The fund and NAV type must be a member of the group on the date, a Remove must remove a scheduled NAV point, and one member and point can have only one override. | [optional] [default to List<ProcessingGroupMemberOverride>]
**referenceListId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**workflowId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**resolvedReferenceList** | [**ReferenceList**](ReferenceList.md) |  | [optional] [default to ReferenceList]
**runAsUserId** | **String** | The id of the user every run the Processing Group starts executes as, typically a service user. Required while a workflow is linked, and cannot be removed while one is. | [optional] [default to String]
**listExceptionFilter** | **String** | A filter selecting reference list items to exclude whenever this Processing Group resolves its reference list. Optional. | [optional] [default to String]
**version** | [**Version**](Version.md) |  | [optional] [default to Version]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.sdk.services.lusid.model.ProcessingGroup;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable URI href = URI.create("http://example.com/href");
ResourceId id = new ResourceId();
@javax.annotation.Nullable String displayName = "example displayName";
@javax.annotation.Nullable String description = "example description";
ProcessingGroupSchedule schedule = new ProcessingGroupSchedule();
@javax.annotation.Nullable List<ProcessingGroupSchedule> scheduleLines = new List<ProcessingGroupSchedule>();
@javax.annotation.Nullable String timeZone = "example timeZone";
@javax.annotation.Nullable List<String> dateExceptions = new List<String>();
@javax.annotation.Nullable List<ProcessingGroupExtraNavPoint> extraNavPoints = new List<ProcessingGroupExtraNavPoint>();
@javax.annotation.Nullable List<ProcessingGroupMemberOverride> memberOverrides = new List<ProcessingGroupMemberOverride>();
ResourceId referenceListId = new ResourceId();
ResourceId workflowId = new ResourceId();
ReferenceList resolvedReferenceList = new ReferenceList();
@javax.annotation.Nullable String runAsUserId = "example runAsUserId";
@javax.annotation.Nullable String listExceptionFilter = "example listExceptionFilter";
Version version = new Version();
@javax.annotation.Nullable List<Link> links = new List<Link>();


ProcessingGroup processingGroupInstance = new ProcessingGroup()
    .href(href)
    .id(id)
    .displayName(displayName)
    .description(description)
    .schedule(schedule)
    .scheduleLines(scheduleLines)
    .timeZone(timeZone)
    .dateExceptions(dateExceptions)
    .extraNavPoints(extraNavPoints)
    .memberOverrides(memberOverrides)
    .referenceListId(referenceListId)
    .workflowId(workflowId)
    .resolvedReferenceList(resolvedReferenceList)
    .runAsUserId(runAsUserId)
    .listExceptionFilter(listExceptionFilter)
    .version(version)
    .links(links);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)