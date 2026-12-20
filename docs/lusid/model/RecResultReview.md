# com.finbourne.sdk.services.lusid.model.RecResultReview
classname RecResultReview
The per-result review axis: the workflow state and the recorded review decision. Always present,  including on Match and Cross.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **String** | The review workflow state: NotRequired, Required or Reviewed. The review configuration sets it. A run sets it to Required when a Force Match no longer holds. Available values: NotRequired, Required, Reviewed. | [default to String]
**decision** | **String** | The recorded review decision. Null until a decision is made. Available values: Acknowledge, FixAtSource, FixAsGroup, Accept, ForceMatch, Tolerate. | [optional] [default to String]
**decisionGroup** | [**RecResultDecisionGroup**](RecResultDecisionGroup.md) |  | [optional] [default to RecResultDecisionGroup]
**asAtDecided** | [**OffsetDateTime**](OffsetDateTime.md) | When the decision was last recorded or affirmed. Null while there is no decision, and on results decided before this field was introduced until they are next decided or affirmed. Filterable and sortable. A null sorts last in either direction. | [optional] [default to OffsetDateTime]
**propagateUntil** | [**OffsetDateTime**](OffsetDateTime.md) | The propagation date given with the decision, or null if none was given. Filterable and sortable. A null sorts last in either direction. | [optional] [default to OffsetDateTime]
**propagated** | **Boolean** | Whether the decision was propagated from the previous instance rather than recorded by a person. Filterable and sortable. | [default to Boolean]
**adoptedBy** | [**RecResultAdoptedBy**](RecResultAdoptedBy.md) |  | [optional] [default to RecResultAdoptedBy]
**closeStreak** | **Boolean** | Whether the standing decision was recorded with closeStreak. False after the decision is cleared and on a propagated decision. Filterable and sortable. | [default to Boolean]
**reviewingInstance** | [**RecResultReviewingInstance**](RecResultReviewingInstance.md) |  | [default to RecResultReviewingInstance]

```java
import com.finbourne.sdk.services.lusid.model.RecResultReview;
import java.util.*;
import java.lang.System;
import java.net.URI;

String status = "example status";
@javax.annotation.Nullable String decision = "example decision";
RecResultDecisionGroup decisionGroup = new RecResultDecisionGroup();
@javax.annotation.Nullable OffsetDateTime asAtDecided = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime propagateUntil = OffsetDateTime.now();
Boolean propagated = true;
RecResultAdoptedBy adoptedBy = new RecResultAdoptedBy();
Boolean closeStreak = true;
RecResultReviewingInstance reviewingInstance = new RecResultReviewingInstance();


RecResultReview recResultReviewInstance = new RecResultReview()
    .status(status)
    .decision(decision)
    .decisionGroup(decisionGroup)
    .asAtDecided(asAtDecided)
    .propagateUntil(propagateUntil)
    .propagated(propagated)
    .adoptedBy(adoptedBy)
    .closeStreak(closeStreak)
    .reviewingInstance(reviewingInstance);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)