# com.finbourne.sdk.services.lusid.model.CashOfferElection
classname CashOfferElection
Election for events that result in cash via a merger or acquisition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cashOfferCurrency** | **String** | Currency of the cash offer | [default to String]
**cashOfferPrice** | **java.math.BigDecimal** | Price per share of the cash offer | [default to java.math.BigDecimal]
**electionKey** | **String** | Unique key associated to this election. | [default to String]
**isChosen** | **Boolean** | Is this the election that has been explicitly chosen from multiple options. | [optional] [default to Boolean]
**isDefault** | **Boolean** | Is this election automatically applied in the absence of an election having been made.  May only be true for one election if multiple are provided. | [optional] [default to Boolean]
**paymentDate** | [**OffsetDateTime**](OffsetDateTime.md) | Optional. The date this option pays. On MergerEvent, RepurchaseOfferEvent, BonusIssueEvent and  ExchangeOfferEvent it sets the settlement date of this option&#39;s transactions; when omitted, the  event-level date applies. Not supported on other events. | [optional] [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.lusid.model.CashOfferElection;
import java.util.*;
import java.lang.System;
import java.net.URI;

String cashOfferCurrency = "example cashOfferCurrency";
java.math.BigDecimal cashOfferPrice = new java.math.BigDecimal("100.00");
String electionKey = "example electionKey";
Boolean isChosen = true;
Boolean isDefault = true;
@javax.annotation.Nullable OffsetDateTime paymentDate = OffsetDateTime.now();


CashOfferElection cashOfferElectionInstance = new CashOfferElection()
    .cashOfferCurrency(cashOfferCurrency)
    .cashOfferPrice(cashOfferPrice)
    .electionKey(electionKey)
    .isChosen(isChosen)
    .isDefault(isDefault)
    .paymentDate(paymentDate);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)