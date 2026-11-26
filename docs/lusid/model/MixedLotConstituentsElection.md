# com.finbourne.sdk.services.lusid.model.MixedLotConstituentsElection
classname MixedLotConstituentsElection

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**electionKey** | **String** |  | [default to String]
**isDefault** | **Boolean** |  | [optional] [default to Boolean]
**isChosen** | **Boolean** |  | [optional] [default to Boolean]
**securitiesConstituents** | [**List&lt;SecurityOfferConstituent&gt;**](SecurityOfferConstituent.md) |  | [optional] [default to List<SecurityOfferConstituent>]
**cashConstituents** | [**List&lt;CashOfferConstituent&gt;**](CashOfferConstituent.md) |  | [optional] [default to List<CashOfferConstituent>]
**costFactor** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**consentFeePrice** | **java.math.BigDecimal** | Optional. The consent fee paid to holders who consent, on top of the exchange consideration. Quoted per 1,000 of face for bonds, using the current notional at the effective date of the event, and per unit for other instruments. Must be greater than 0. Required together with ConsentFeeCurrency, and only supported on an ExchangeOfferEvent. | [optional] [default to java.math.BigDecimal]
**consentFeeCurrency** | **String** | Optional. Currency of the consent fee. Required if a consent fee price is provided, and only supported on an ExchangeOfferEvent. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.MixedLotConstituentsElection;
import java.util.*;
import java.lang.System;
import java.net.URI;

String electionKey = "example electionKey";
Boolean isDefault = true;
Boolean isChosen = true;
@javax.annotation.Nullable List<SecurityOfferConstituent> securitiesConstituents = new List<SecurityOfferConstituent>();
@javax.annotation.Nullable List<CashOfferConstituent> cashConstituents = new List<CashOfferConstituent>();
@javax.annotation.Nullable java.math.BigDecimal costFactor = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal consentFeePrice = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable String consentFeeCurrency = "example consentFeeCurrency";


MixedLotConstituentsElection mixedLotConstituentsElectionInstance = new MixedLotConstituentsElection()
    .electionKey(electionKey)
    .isDefault(isDefault)
    .isChosen(isChosen)
    .securitiesConstituents(securitiesConstituents)
    .cashConstituents(cashConstituents)
    .costFactor(costFactor)
    .consentFeePrice(consentFeePrice)
    .consentFeeCurrency(consentFeeCurrency);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)