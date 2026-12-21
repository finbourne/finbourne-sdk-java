# com.finbourne.sdk.services.lusid.model.RealisedGainLossRecognition
classname RealisedGainLossRecognition
For a sale on a NAV type that recognises amortisation on a schedule: the amortisation the sold units had recognised  at the last recognition date before the sale, and the catch-up the sale realises on top of it. Together they are  the sale's realised amortisation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recognitionDate** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**previouslyRecognised** | [**AmortisationComponents**](AmortisationComponents.md) |  | [optional] [default to AmortisationComponents]
**previouslyRecognisedPortfolioCcy** | [**AmortisationComponents**](AmortisationComponents.md) |  | [optional] [default to AmortisationComponents]
**catchUp** | [**AmortisationComponents**](AmortisationComponents.md) |  | [optional] [default to AmortisationComponents]
**catchUpPortfolioCcy** | [**AmortisationComponents**](AmortisationComponents.md) |  | [optional] [default to AmortisationComponents]

```java
import com.finbourne.sdk.services.lusid.model.RealisedGainLossRecognition;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime recognitionDate = OffsetDateTime.now();
AmortisationComponents previouslyRecognised = new AmortisationComponents();
AmortisationComponents previouslyRecognisedPortfolioCcy = new AmortisationComponents();
AmortisationComponents catchUp = new AmortisationComponents();
AmortisationComponents catchUpPortfolioCcy = new AmortisationComponents();


RealisedGainLossRecognition realisedGainLossRecognitionInstance = new RealisedGainLossRecognition()
    .recognitionDate(recognitionDate)
    .previouslyRecognised(previouslyRecognised)
    .previouslyRecognisedPortfolioCcy(previouslyRecognisedPortfolioCcy)
    .catchUp(catchUp)
    .catchUpPortfolioCcy(catchUpPortfolioCcy);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)