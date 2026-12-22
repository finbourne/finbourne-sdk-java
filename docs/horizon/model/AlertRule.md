# com.finbourne.sdk.services.horizon.model.AlertRule
classname AlertRule
An alert rule on an integration instance. Finbourne.Horizon.Integrations.Web.Dto.AlertRule.Type selects the rule and decides which of the optional fields apply. A field that does not belong to the selected type is rejected.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **String** | The rule type (Allowed: MustStartBy, CompleteBy, MaxDuration, FailedAfterRetries, ConsecutiveFailures, MinimumRecords, FailedOrSkipped, Stale, DisabledOrUnscheduled, SchemaChanged) | [default to String]
**severity** | **Integer** | The severity alerts from this rule are raised at, as a whole number: 1 Critical (pages on-call for a client-facing outage), 2 High (needs action today), 3 Medium (a missed or late run), 4 Low (an overrun or record-count check), 5 Informational (never pages). Optional: when omitted, the rule type&#39;s default applies, Medium for MustStartBy, CompleteBy, FailedAfterRetries and Stale; High for ConsecutiveFailures, DisabledOrUnscheduled and SchemaChanged; Low for MaxDuration, MinimumRecords and FailedOrSkipped. | [optional] [default to Integer]
**timeOfDay** | **String** | MustStartBy and CompleteBy. The local time of day, as HH:mm, that is the deadline. Either this or AfterScheduleMinutes. | [optional] [default to String]
**timeZone** | **String** | MustStartBy and CompleteBy. The IANA or Windows time zone id that TimeOfDay is expressed in. The schedule&#39;s zone when omitted. | [optional] [default to String]
**daysOfWeek** | **List&lt;String&gt;** | MustStartBy and CompleteBy. The days the rule applies on, by name (e.g. Monday). Every day when omitted. | [optional] [default to List<String>]
**graceMinutes** | **Integer** | MustStartBy, CompleteBy and DisabledOrUnscheduled. Minutes past the deadline, or since the instance was disabled, before the condition counts as a breach. 0 when omitted. | [optional] [default to Integer]
**afterScheduleMinutes** | **Integer** | MustStartBy and CompleteBy. The deadline is this many minutes after each cron occurrence of the instance&#39;s time trigger. Either this or TimeOfDay. | [optional] [default to Integer]
**approachingAt** | **java.math.BigDecimal** | MustStartBy and CompleteBy. Raise an Informational early warning when this fraction (0 to 1 exclusive) of the time from the schedule occurrence to the deadline has passed with no run. No early warning when omitted. | [optional] [default to java.math.BigDecimal]
**maxMinutes** | **Integer** | MaxDuration. Alert once a run has been running for longer than this many minutes. Minimum 10. Either this or BaselineMultiplier. | [optional] [default to Integer]
**includePaused** | **Boolean** | MaxDuration. Also measure paused runs. False when omitted. | [optional] [default to Boolean]
**baselineMultiplier** | **java.math.BigDecimal** | MaxDuration. Alert once a run exceeds this multiple of the median duration of recent successful runs, never less than 5 minutes. Either this or MaxMinutes. | [optional] [default to java.math.BigDecimal]
**baselineRuns** | **Integer** | MaxDuration and MinimumRecords. How many recent completed runs the baseline median is taken over. 14 when neither this nor BaselineDays is set. Either this or BaselineDays. A baseline never spans more than 60 runs. | [optional] [default to Integer]
**alertOnFirstFailure** | **Boolean** | FailedAfterRetries only. Also alert on the first failure of a retry chain, not only when the retries are exhausted. False when omitted. | [optional] [default to Boolean]
**count** | **Integer** | ConsecutiveFailures only. How many consecutive failed runs, with no success between, raise the alert. 3 when omitted. | [optional] [default to Integer]
**baselineFloor** | **java.math.BigDecimal** | MinimumRecords. Alert when a completed run processed fewer records than this fraction (0 to 1) of the baseline median. | [optional] [default to java.math.BigDecimal]
**maxFailedCount** | **Integer** | FailedOrSkipped. Alert when more than this many records of an ended run failed. | [optional] [default to Integer]
**maxFailedPercent** | **java.math.BigDecimal** | FailedOrSkipped. Alert when more than this percentage (0 to 100) of an ended run&#39;s records failed. | [optional] [default to java.math.BigDecimal]
**maxSkippedCount** | **Integer** | FailedOrSkipped. Alert when more than this many records of an ended run were skipped. | [optional] [default to Integer]
**maxSkippedPercent** | **java.math.BigDecimal** | FailedOrSkipped. Alert when more than this percentage (0 to 100) of an ended run&#39;s records were skipped. | [optional] [default to java.math.BigDecimal]
**countUnfinishedAsFailed** | **Boolean** | FailedOrSkipped. Count records that reached neither Loaded nor Failed as failed. False when omitted. | [optional] [default to Boolean]
**staleAfterMinutes** | **Integer** | Stale only. Alert when no run has started for this many minutes. Measured from the instance&#39;s creation until its first run. | [optional] [default to Integer]
**activeWindow** | **String** | Stale only. The local window, as HH:mm-HH:mm in the trigger&#39;s time zone, inside which silence counts. A window ending before it starts spans midnight. Around the clock when omitted. | [optional] [default to String]
**baselineDays** | **Integer** | MaxDuration and MinimumRecords. Take the baseline over the completed runs of the last this many days instead of a fixed number of runs, the most recent 60 of them at most. Either this or BaselineRuns. | [optional] [default to Integer]
**baselineMode** | **String** | MinimumRecords only. Which earlier runs the baseline is taken over (Allowed: AllRuns, SameWeekday, MonthEndOnly). AllRuns when omitted. MonthEndOnly compares only runs completed on the last weekday of a month (trigger time zone, holidays not considered) with each other. Minimum applies to every run. | [optional] [default to String]
**minimumFloor** | **Integer** | MaxDuration only. The baseline limit is never below this many minutes. 5 when omitted. | [optional] [default to Integer]
**scheduleScope** | **String** | MustStartBy, CompleteBy and FailedAfterRetries. With ScheduleCode, applies the rule to a LUSID Scheduler schedule instead of this instance&#39;s runs. The schedule&#39;s own cron and time zone drive the deadline. | [optional] [default to String]
**scheduleCode** | **String** | MustStartBy, CompleteBy and FailedAfterRetries. The code of the LUSID Scheduler schedule, with ScheduleScope. | [optional] [default to String]
**ignoreAdded** | **Boolean** | SchemaChanged only. Do not alert when columns were only added. False when omitted. | [optional] [default to Boolean]
**watchedFields** | **List&lt;String&gt;** | SchemaChanged only. Alert only when one of these columns is added or removed. Every column when omitted. | [optional] [default to List<String>]
**state** | **String** | Read only. The rule&#39;s current state on this instance: OK, Approaching or Breached. Ignored on create and update. | [optional] [readonly] [default to String]
**lastEvaluatedAt** | [**OffsetDateTime**](OffsetDateTime.md) | Read only. When the monitoring service last evaluated the rules. Ignored on create and update. | [optional] [readonly] [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.horizon.model.AlertRule;
import java.util.*;
import java.lang.System;
import java.net.URI;

String type = "example type";
@javax.annotation.Nullable Integer severity = new Integer("100.00");
@javax.annotation.Nullable String timeOfDay = "example timeOfDay";
@javax.annotation.Nullable String timeZone = "example timeZone";
@javax.annotation.Nullable List<String> daysOfWeek = new List<String>();
@javax.annotation.Nullable Integer graceMinutes = new Integer("100.00");
@javax.annotation.Nullable Integer afterScheduleMinutes = new Integer("100.00");
@javax.annotation.Nullable java.math.BigDecimal approachingAt = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable Integer maxMinutes = new Integer("100.00");
@javax.annotation.Nullable Boolean includePaused = true;
@javax.annotation.Nullable java.math.BigDecimal baselineMultiplier = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable Integer baselineRuns = new Integer("100.00");
@javax.annotation.Nullable Boolean alertOnFirstFailure = true;
@javax.annotation.Nullable Integer count = new Integer("100.00");
@javax.annotation.Nullable java.math.BigDecimal baselineFloor = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable Integer maxFailedCount = new Integer("100.00");
@javax.annotation.Nullable java.math.BigDecimal maxFailedPercent = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable Integer maxSkippedCount = new Integer("100.00");
@javax.annotation.Nullable java.math.BigDecimal maxSkippedPercent = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable Boolean countUnfinishedAsFailed = true;
@javax.annotation.Nullable Integer staleAfterMinutes = new Integer("100.00");
@javax.annotation.Nullable String activeWindow = "example activeWindow";
@javax.annotation.Nullable Integer baselineDays = new Integer("100.00");
@javax.annotation.Nullable String baselineMode = "example baselineMode";
@javax.annotation.Nullable Integer minimumFloor = new Integer("100.00");
@javax.annotation.Nullable String scheduleScope = "example scheduleScope";
@javax.annotation.Nullable String scheduleCode = "example scheduleCode";
@javax.annotation.Nullable Boolean ignoreAdded = true;
@javax.annotation.Nullable List<String> watchedFields = new List<String>();
@javax.annotation.Nullable String state = "example state";
@javax.annotation.Nullable OffsetDateTime lastEvaluatedAt = OffsetDateTime.now();


AlertRule alertRuleInstance = new AlertRule()
    .type(type)
    .severity(severity)
    .timeOfDay(timeOfDay)
    .timeZone(timeZone)
    .daysOfWeek(daysOfWeek)
    .graceMinutes(graceMinutes)
    .afterScheduleMinutes(afterScheduleMinutes)
    .approachingAt(approachingAt)
    .maxMinutes(maxMinutes)
    .includePaused(includePaused)
    .baselineMultiplier(baselineMultiplier)
    .baselineRuns(baselineRuns)
    .alertOnFirstFailure(alertOnFirstFailure)
    .count(count)
    .baselineFloor(baselineFloor)
    .maxFailedCount(maxFailedCount)
    .maxFailedPercent(maxFailedPercent)
    .maxSkippedCount(maxSkippedCount)
    .maxSkippedPercent(maxSkippedPercent)
    .countUnfinishedAsFailed(countUnfinishedAsFailed)
    .staleAfterMinutes(staleAfterMinutes)
    .activeWindow(activeWindow)
    .baselineDays(baselineDays)
    .baselineMode(baselineMode)
    .minimumFloor(minimumFloor)
    .scheduleScope(scheduleScope)
    .scheduleCode(scheduleCode)
    .ignoreAdded(ignoreAdded)
    .watchedFields(watchedFields)
    .state(state)
    .lastEvaluatedAt(lastEvaluatedAt);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)