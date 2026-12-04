# com.finbourne.sdk.services.lusid.model.ProcessingGroupSchedule
classname ProcessingGroupSchedule
A schedule line of a Processing Group: a date range plus tenor / roll / business-day conventions and holiday  calendars that generate the dates, or an explicit override set of dates, run at the line's times of day.  Modelled on the valuation schedule shape, without the bitemporal timeline fields.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effectiveFrom** | **String** | The start of the date range over which the schedule is generated. | [optional] [default to String]
**effectiveAt** | **String** | The end of the date range over which the schedule is generated. Optional: without it the line is open-ended  and runs until it is given an end. | [optional] [default to String]
**tenor** | **String** | Tenor, e.g. \&quot;1D\&quot;, \&quot;1M\&quot;, used to generate the date schedule between EffectiveFrom and EffectiveAt. | [optional] [default to String]
**rollConvention** | **String** | When Tenor is \&quot;1M\&quot; or longer, the rule used to generate the date schedule, e.g. \&quot;EndOfMonth\&quot; or \&quot;1\&quot;. | [optional] [default to String]
**holidayCalendars** | **List&lt;String&gt;** | The holiday calendar(s), by name, in the scope of the Processing Group, used when determining business days  for the schedule. Combined with HolidayCalendarIds. | [optional] [default to List<String>]
**scheduleDates** | **List&lt;String&gt;** | If given, the exact set of dates on which to execute. Overrides the generated schedule. On a line with  TimesOfDay a date-only entry runs at each time of day, and an entry with a time runs at that local time. | [optional] [default to List<String>]
**businessDayConvention** | **String** | When Tenor is not \&quot;1D\&quot;, the convention (e.g. \&quot;MF\&quot;) used to roll dates that land on non-business days. | [optional] [default to String]
**timeZone** | **String** | The IANA approved time zone (tzdb id, e.g. \&quot;Europe/London\&quot;) of the schedule, when given as the Processing  Group&#39;s single schedule: it is then the group&#39;s time zone. On a schedule line leave it empty and give the  time zone on the group. Optional. | [optional] [default to String]
**businessDayOffset** | **Integer** | If given, the number of good business days (per the holiday calendars) added to each generated  date. Can be negative. For example, the 10th business day of each month is a \&quot;1M\&quot; tenor with an  \&quot;EndOfMonth\&quot; roll convention and a business day offset of 10. Not applied to explicit ScheduleDates, which run as given. | [optional] [default to Integer]
**dateExceptions** | **List&lt;String&gt;** | The date exceptions of the schedule, when given as the Processing Group&#39;s single schedule: they are then the  group&#39;s DateExceptions. On a schedule line leave them empty and give them on the group. | [optional] [default to List<String>]
**timesOfDay** | **List&lt;String&gt;** | The local times of day, as HH:mm in the TimeZone, at which the line runs on each of its dates, e.g.  [\&quot;13:00\&quot;, \&quot;15:00\&quot;]. Either every schedule line of a group has times of day or none does. | [optional] [default to List<String>]
**navProductionStage** | **String** | The NAV production stage the line&#39;s NAV points produce: Estimate, Candidate or Final. Defaults to Estimate.  Where two lines give the same NAV point, the more advanced stage applies. Available values: Estimate, Candidate, Final. | [optional] [default to String]
**holidayCalendarIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) | The holiday calendar(s), by scope and code, used when determining business days for the schedule. A  calendar from any scope can be given. Combined with HolidayCalendars. | [optional] [default to List<ResourceId>]

```java
import com.finbourne.sdk.services.lusid.model.ProcessingGroupSchedule;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String effectiveFrom = "example effectiveFrom";
@javax.annotation.Nullable String effectiveAt = "example effectiveAt";
@javax.annotation.Nullable String tenor = "example tenor";
@javax.annotation.Nullable String rollConvention = "example rollConvention";
@javax.annotation.Nullable List<String> holidayCalendars = new List<String>();
@javax.annotation.Nullable List<String> scheduleDates = new List<String>();
@javax.annotation.Nullable String businessDayConvention = "example businessDayConvention";
@javax.annotation.Nullable String timeZone = "example timeZone";
@javax.annotation.Nullable Integer businessDayOffset = new Integer("100.00");
@javax.annotation.Nullable List<String> dateExceptions = new List<String>();
@javax.annotation.Nullable List<String> timesOfDay = new List<String>();
@javax.annotation.Nullable String navProductionStage = "example navProductionStage";
@javax.annotation.Nullable List<ResourceId> holidayCalendarIds = new List<ResourceId>();


ProcessingGroupSchedule processingGroupScheduleInstance = new ProcessingGroupSchedule()
    .effectiveFrom(effectiveFrom)
    .effectiveAt(effectiveAt)
    .tenor(tenor)
    .rollConvention(rollConvention)
    .holidayCalendars(holidayCalendars)
    .scheduleDates(scheduleDates)
    .businessDayConvention(businessDayConvention)
    .timeZone(timeZone)
    .businessDayOffset(businessDayOffset)
    .dateExceptions(dateExceptions)
    .timesOfDay(timesOfDay)
    .navProductionStage(navProductionStage)
    .holidayCalendarIds(holidayCalendarIds);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)