# Fakers

## Introduction
Google Play Billing provides a wide variety of fakers, that are used to generate fake data required for testing or seeding purposes. We'll cover all the available fakers in this document:

## List Of available fakers:
- [Time](#time)
- [Price](#price)
- [PriceChangeState](#pricechangestate)
- [SubscriptionPriceChange](#subscriptionpricechange)
- [AcknowledgementState](#acknowledgementstate)
- [CancelReason](#cancelreason)
- [CancelSurveyReason](#cancelsurveyreason)
- [ConsumptionState](#consumptionstate)
- [IntroductoryPriceInfo](#introductorypriceinfo)
- [SubscriptionCancelSurveyResult](#subscriptioncancelsurveyresult)
- [PurchaseType](#purchasetype)
- [Cancellation](#cancellation)
- [PromotionType](#promotiontype)
- [PurchaseState](#purchasestate)

## Time
The `Imdhemy\GooglePlay\ValueObjects\Time` class has the following fakers:

| Method | Description |
| --- | --- | 
| fake | Generates a fake Time object |
| fakeBetween | Generates a fake Time object between the submitted DateTime objects |
| fakeAfter | Generates a fake Time object after the submitted DateTime object |
| fakeBefore | Generates a fake Time object before the submitted DateTime object |
| fakeFuture | Generate a future fake Time object |
| fakePast | Generated a past fake Time object |

```php
$fakeTime = Time::fake();

$now = new DateTime();
$fakeTimeInRanges = Time::fakeBetween($now, $now->modify("+1 year"));
```

## Price
The `Imdhemy\GooglePlay\ValueObjects\Price` class has the following faker:
```php
$fakePrice = Price::fake(); // random price micros and random currency code
$anotherFakePrice = Price::fake(1000, 'USD'); // the both params are optional
```

## PriceChangeState
The `Imdhemy\GooglePlay\ValueObjects\PriceChangeState` class has the following fakers:
| method | Description |
| --- | --- |
| fake | Generates a fake PriceChangeState object |
| fakeOutstanding | Generates a fake PriceChangeState object with [Outstanding value](https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.subscriptions#SubscriptionPriceChange) |
| fakeAccepted | Generates a fake PriceChangeState object with [Accepted value](https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.subscriptions#SubscriptionPriceCha) |
```php
$priceChangeState = PriceChangeState::fake();
$outstandingOne = PriceChangeState::fakeOutstanding();
$acceptedOne = PriceChangeState::fakeAccepted();
```

## SubscriptionPriceChange
The class `Imdhemy\GooglePlay\ValueObjects\SubscriptionPriceChange` class has the following fakers:
| Method | Description |
| --- | --- |
| fake | Generates a fake SubscriptionPriceChange object |
| fakeWithPrice | Generate a fake SubscriptionPriceChange with the submitted Price |
| fakeWithPriceChangeState | Generates a fake SubscriptionPriceChange with the submitted PriceChangeState |
```php
$subscriptionPriceChange = SubscriptionPriceChange::fake();

$price = Price::fake(1000);
$priceChange = SubscriptionPriceChange::fakeWithPrice($price);

$state = PriceChangeState::fakeAccepted();
$acceptedSubscriptionPriceChange = SubscriptionPriceChange::fakeWithPriceChangeState($state);
```

## AcknowledgementState
The class `Imdhemy\GooglePlay\ValueObjects\AcknowledgementState` has the following fakers:
| Method | Description |
| --- | --- |
| fake | Generates a fake AcknowledgementState object. |
| fakeIsAcknowledged | Generate a fake acknowledged fakeIsAcknowledged object.
| fakeNotAcknowledged | Generates a fake not-acknowledged fakeIsAcknowledged object.|

```php
$acknowledgementState = AcknowledgementState::fake();
```

## CancelReason
The class `Imdhemy\GooglePlay\ValueObjects\CancelReason` has the following fakers:
| Method | Description |
| --- | --- |
| fake | Generates a fake CancelReason object |
| fakeCanceledByUser | Generates a fake canceled by user CancelReason object |
| fakeCanceledBySystem | Generates a fake canceled by system CancelReascon object |
| fakeReplacedByNewSubscription | Generates a fake replaced by new subscription CancelReason object |
| fakeCanceledByDeveloper | Generates a fake canceled by developer CancelReason object |

## CancelSurveyReason
The class `Imdhemy\GooglePlay\ValueObjects\CancelSurveyReason` has the following fakers:
| Method | Description |
| --- | --- |
| fake | Generates a fake CancelSurveyReason object |
| fakeOther | Generate a fake (Other) CancelSurveyReason object |
| fakeDoNotUseEnough | Generate a fake (do not use enough) CancelSurveyReason object |
| fakeTechnical | Generate a fake (technical) CancelSurveyReason object |
| fakeCost | Generate a fake (cost) CancelSurveyReason object |
| fakeFoundBetterApp | Generate a fake (found better app) CancelSurveyReason object |

## ConsumptionState
The class `Imdhemy\GooglePlay\ValueObjects\ConsumptionState` has the following fakers:
| Method | Description |
| --- | --- |
| fake | Generates a fake ConsumptionState object |
| fakeConsumed | Generates a fake (consumed) ConsumptionState object |
| fakeNotConsumed | Generates a fake (not consumed) ConsumptionState object |

## IntroductoryPriceInfo
The class `Imdhemy\GooglePlay\ValueObjects\IntroductoryPriceInfo` has the following fakers:
| Method | Description |
| --- | --- |
| fake | Generates a fake IntroductoryPriceInfo object |

## SubscriptionCancelSurveyResult
The class `Imdhemy\GooglePlay\ValueObjects\SubscriptionCancelSurveyResult` has the following fakers:
| Method | Description |
| --- | --- |
| fake | Generates a fake SubscriptionCancelSurveyResult object |

```php
$surveryResult = SubscriptionCancelSurveyResult::fake();
// You can define a fake cancel survey reason
$reason = CancelSurveyReason::fake();
$surveyResult = SubscriptionCancelSurveyResult::fake($reason, 'User input can be optionally submitted here!');
```
## PurchaseType
The `Imdhemy\GooglePlay\ValueObjects\PurchaseType` class has the following fakers:
| Method | Description |
| --- | --- |
| fake | Generates a fake PurchaseType object |
| fakeTest | Generates a fake (test) PurchaseType object |
| fakePromo | Generates a fake (promo) PurchaseType object |
| fakeRewarded | Generates a fake (rewarded) PurchaseType object

## Cancellation
The `Imdhemy\GooglePlay\ValueObjects\Cancellation` class has the following fakers:
| Method | Description |
| --- | --- |
| fake | Generates a fake Cancellation object |

## PromotionType
The `Imdhemy\GooglePlay\ValueObjects\PromotionType` class has the following fakers:
| Method | Description |
| --- | --- |
| fake | Generates a fake PromotionType object |

## PurchaseState
The `Imdhemy\GooglePlay\ValueObjects\PurchaseState` class has the following fakers:
| Method | Description |
| --- | --- |
| fake | Generates a fake PurchaseState object |
| fakePurchased | Generates a fake (purchased) PurchaseState object |
| fakeCanceled | Generates a fake (canceled) PurchaseState object |
| fakePending | Generates a fake (pending) PurchaseState object |