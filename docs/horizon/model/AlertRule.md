# com.finbourne.sdk.services.horizon.model.AlertRule
classname AlertRule
An alert rule on an integration instance. Finbourne.Horizon.Integrations.Web.Dto.AlertRule.Type selects the rule and decides which of the optional fields apply. A field that does not belong to the selected type is rejected.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **String** | The rule type (Allowed: MustStartBy, CompleteBy, MaxDuration, FailedAfterRetries, ConsecutiveFailures, MinimumRecords, FailedOrSkipped, Stale, DisabledOrUnscheduled) | [default to String]
**severity** | **String** | The severity alerts from this rule are raised at (Allowed: Critical, High, Medium, Low, Informational). Critical pages on-call for a client-facing outage. High needs action today. Medium is a missed or late run. Low is an overrun or record-count check. Informational never pages. Defaults per type when omitted are Medium for MustStartBy, CompleteBy, FailedAfterRetries and Stale, High for ConsecutiveFailures and DisabledOrUnscheduled, and Low for MaxDuration, MinimumRecords and FailedOrSkipped. | [optional] [default to String]
**timeOfDay** | **String** | MustStartBy and CompleteBy. The local time of day, as HH:mm, that is the deadline. Either this or AfterScheduleMinutes. | [optional] [default to String]
**timeZone** | **String** | MustStartBy and CompleteBy. The IANA or Windows time zone id that TimeOfDay is expressed in. The schedule&#39;s zone when omitted. | [optional] [default to String]
**daysOfWeek** | **List&lt;String&gt;** | MustStartBy and CompleteBy. The days the rule applies on, by name (e.g. Monday). Every day when omitted. | [optional] [default to List<String>]
**graceMinutes** | **Integer** | MustStartBy, CompleteBy and DisabledOrUnscheduled. Minutes past the deadline, or since the instance was disabled, before the condition counts as a breach. 0 when omitted. | [optional] [default to Integer]
**afterScheduleMinutes** | **Integer** | MustStartBy and CompleteBy. The deadline is this many minutes after each cron occurrence of the instance&#39;s time trigger. Either this or TimeOfDay. | [optional] [default to Integer]
**approachingAt** | **java.math.BigDecimal** | MustStartBy and CompleteBy. Raise an Informational early warning when this fraction (0 to 1 exclusive) of the time from the schedule occurrence to the deadline has passed with no run. No early warning when omitted. | [optional] [default to java.math.BigDecimal]
**maxMinutes** | **Integer** | MaxDuration. Alert once a run has been running for longer than this many minutes. Minimum 10. Either this or BaselineMultiplier. | [optional] [default to Integer]
**includePaused** | **Boolean** | MaxDuration. Also measure paused runs. False when omitted. | [optional] [default to Boolean]
**baselineMultiplier** | **java.math.BigDecimal** | MaxDuration. Alert once a run exceeds this multiple of the median duration of recent successful runs, never less than 5 minutes. Either this or MaxMinutes. | [optional] [default to java.math.BigDecimal]
**baselineRuns** | **Integer** | MaxDuration and MinimumRecords. How many recent completed runs the baseline median is taken over. 14 when omitted. | [optional] [default to Integer]
**alertOnFirstFailure** | **Boolean** | FailedAfterRetries only. Also alert on the first failure of a retry chain, not only when the retries are exhausted. False when omitted. | [optional] [default to Boolean]
**count** | **Integer** | ConsecutiveFailures only. How many consecutive failed runs, with no success between, raise the alert. 3 when omitted. | [optional] [default to Integer]
**baselineFloor** | **java.math.BigDecimal** | MinimumRecords. Alert when a completed run processed fewer records than this fraction (0 to 1) of the baseline median. | [optional] [default to java.math.BigDecimal]
**maxFailedCount** | **Integer** | FailedOrSkipped. Alert when more than this many records of an ended run failed. | [optional] [default to Integer]
**maxFailedPercent** | **java.math.BigDecimal** | FailedOrSkipped. Alert when more than this percentage (0 to 100) of an ended run&#39;s records failed. | [optional] [default to java.math.BigDecimal]
**maxSkippedCount** | **Integer** | FailedOrSkipped. Alert when more than this many records of an ended run were skipped. | [optional] [default to Integer]
**maxSkippedPercent** | **java.math.BigDecimal** | FailedOrSkipped. Alert when more than this percentage (0 to 100) of an ended run&#39;s records were skipped. | [optional] [default to java.math.BigDecimal]
**countUnfinishedAsFailed** | **Boolean** | FailedOrSkipped. Count records that reached neither Loaded nor Failed as failed. False when omitted. | [optional] [default to Boolean]
**staleAfterMinutes** | **Integer** | Stale only. Alert when no run has started for this many minutes. Measured from the instance&#39;s creation until its first run. | [optional] [default to Integer]

```java
import com.finbourne.sdk.services.horizon.model.AlertRule;
import java.util.*;
import java.lang.System;
import java.net.URI;

String type = "example type";
@javax.annotation.Nullable String severity = "example severity";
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
    .staleAfterMinutes(staleAfterMinutes);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)