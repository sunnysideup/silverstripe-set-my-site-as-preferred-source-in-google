# Set my site as preferred source in Google

[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-set-my-site-as-preferred-source-in-google.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-set-my-site-as-preferred-source-in-google)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-set-my-site-as-preferred-source-in-google/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-set-my-site-as-preferred-source-in-google/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-set-my-site-as-preferred-source-in-google/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-set-my-site-as-preferred-source-in-google?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/set-my-site-as-preferred-source-in-google/version)](https://packagist.org/packages/sunnysideup/set-my-site-as-preferred-source-in-google)
[![License](https://poser.pugx.org/sunnysideup/set-my-site-as-preferred-source-in-google/license)](https://packagist.org/packages/sunnysideup/set-my-site-as-preferred-source-in-google)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/set-my-site-as-preferred-source-in-google/d/monthly)](https://packagist.org/packages/sunnysideup/set-my-site-as-preferred-source-in-google)

## TL;DR

Anywhere in your php code you can add:

```php

use Sunnysideup\SetMySiteAsPreferredSourceInGoogle\GetLink;

class MyClass 
{

    function MyLink(): string
    {
        return return GetLink::link_only();
    }


    function MyATag(): string
    {
        return return GetLink::a_tag();
    }
}

```

## Requirements

See [composer.json](composer.json) for details.

### Suggested modules

See [composer.json](composer.json) for details.

## Installation

```shell
composer require sunnysideup/set-my-site-as-preferred-source-in-google
```

### Configuration

In the `_config` folder you will find the `set-my-site-as-preferred-source-in-google.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

1. copy these `set-my-site-as-preferred-source-in-google.yml.example` files into your
   `app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
2. remove the .example extension,
3. delete the lines you do not care about, and
4. adjust the configurations that you would like to use.

## Contributing

We welcome any contributions.
See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance

You can pay us to create an improved / adapted version of this module for your own projects.
Please contact us if you like to find out more: [www.sunnysideup.co.nz](https://www.sunnysideup.co.nz).
For example, we can write tests for this module.

## Author

Sunny Side Up Ltd.

## Looking for Silverstripe Modules?

To find other modules, please visit [ssmods.com](https://ssmods.com/).
