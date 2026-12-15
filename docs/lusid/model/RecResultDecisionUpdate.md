# com.finbourne.sdk.services.lusid.model.RecResultDecisionUpdate
classname RecResultDecisionUpdate
The decision update within a batch review item. Omitting the object leaves the existing decision  untouched; a null value nullifies it (dissolving any group).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **String** | The decision value. Null nullifies the decision. Available values: Acknowledge, FixAtSource, FixAsGroup, Accept, ForceMatch, Tolerate. | [optional] [default to String]
**affirm** | **Boolean** | Whether to affirm an existing decision (e.g. after revisions were requested). | [optional] [default to Boolean]
**coreRulesExcused** | **List&lt;String&gt;** | The ruleNames of the core rules excused by a ForceMatch. Identical on every group member; non-null only for ForceMatch. | [optional] [default to List<String>]
**propagateUntil** | **String** | A date-time or cut label up to which the decision propagates to later instances. Exclusive: an instance instantiated on it does not receive the decision. Allowed with any decision value, not with affirm or without a value. Must be later than the asAtInstantiated of the result&#39;s instance. Identical on every member of a group decision. Recording a decision again replaces it; omitting it leaves none. | [optional] [default to String]
**closeStreak** | **Boolean** | Close the open earlier members of the target&#39;s streak as ClosedBySuccessor too. Allowed only with value Accept or ForceMatch. Defaults to false. Recording the decision again reopens the members it closed. Affirming closes any member that has become eligible since. | [optional] [default to Boolean]

```java
import com.finbourne.sdk.services.lusid.model.RecResultDecisionUpdate;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String value = "example value";
Boolean affirm = true;
@javax.annotation.Nullable List<String> coreRulesExcused = new List<String>();
@javax.annotation.Nullable String propagateUntil = "example propagateUntil";
@javax.annotation.Nullable Boolean closeStreak = true;


RecResultDecisionUpdate recResultDecisionUpdateInstance = new RecResultDecisionUpdate()
    .value(value)
    .affirm(affirm)
    .coreRulesExcused(coreRulesExcused)
    .propagateUntil(propagateUntil)
    .closeStreak(closeStreak);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)