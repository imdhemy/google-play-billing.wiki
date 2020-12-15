# Fakers

## Introduction
Google Play Billing provides a wide variety of fakers, that are used to generate fake data required for testing or seeding purposes. We'll cover all the available fakers in this document:

## List Of available fakers:
- [Time](#time)
- [Price](#price)

## Time
The `Imdhemy\GooglePlay\ValueObjects\Time` class has the following fakers:

| method | Description |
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