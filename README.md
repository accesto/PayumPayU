# PayU payment gateway for [payum](http://payum.org)

> [!WARNING]
> **This package is abandoned and no longer maintained.**
> Please use [answear/payum-pay-u](https://github.com/answear/PayumPayU) instead.

This component allows to use PayU payments system with payum.
It can be used both in pure php or in symfony (Payum bundle preferable).

## Migration

```bash
composer remove accesto/payum-pay-u
composer require answear/payum-pay-u
```

The replacement is not a drop-in one. Before you switch, note that:

* it requires a newer stack: version 4.0.1 needs PHP 8.2+ and Symfony 7 or 8 components,
* the namespace is `Answear\Payum\PayU` instead of `Accesto\Component\Payum\PayU`,
* the gateway is configured differently, see [its README](https://github.com/answear/PayumPayU#readme),
* its README lists the `recurring` order parameter as a missing feature, so check this first if you use recurring payments.

## Known issues

These will not be fixed in this package:

* `0.3.1` does not work on PHP 8.
* On `dev-master`, `NotifyAction` overwrites the stored PayU order id with the one from the notification, without verifying the notification signature. Verify notifications on your side if you still use this version.

## Documentation
* [standalone](Resources/doc/standalone.md)
* [symfony](Resources/doc/symfony.md)
* [symfony with Payum2](Resources/doc/symfonyAndPayum2.md)
