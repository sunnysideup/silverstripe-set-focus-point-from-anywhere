# Set an Image Focus Point from Anywhere

[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-set-focus-point-from-anywhere.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-set-focus-point-from-anywhere)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-set-focus-point-from-anywhere/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-set-focus-point-from-anywhere/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-set-focus-point-from-anywhere/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-set-focus-point-from-anywhere?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/set-focus-point-from-anywhere/version)](https://packagist.org/packages/sunnysideup/set-focus-point-from-anywhere)
[![License](https://poser.pugx.org/sunnysideup/set-focus-point-from-anywhere/license)](https://packagist.org/packages/sunnysideup/set-focus-point-from-anywhere)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/set-focus-point-from-anywhere/d/monthly)](https://packagist.org/packages/sunnysideup/set-focus-point-from-anywhere)

## TL;DR

This module allows you to set a focus point from anywhere.  The reason we created this was because the original focus point module - https://github.com/jonom/silverstripe-focuspoint/ - as amazing as it is - was not working so well (UX wise) in some situations (too many clicks).

To explain that in a bit more detail: when you are editing a record in the CMS (e.g. My List of Houses for Sale - with a nice picture), you have to change context two times to get to the focus point setter. You are editing a record, you need to view the image (new click, new context), then change to "edit" mode (new click, new context). So, we have developed a small module that allows you to set the focus point right next to the upload field.

Here is how you can use the field:

```php

namespace MyCompany\App;

use Sunnysideup\SetFocusPointFromAnywhere\Form\SetImageFocusField;


class ImageBlock extends DataObject (or BaseElement or whatever)
{

    private static $has_one = [
        'MyImage' => Image::class,
    ];

    private static $owns = [
        'MyImage',
    ];

    public function getCMSFields()
    {
        $fields = parent::getCMSFields();

        $myImage = $this->MyImage();
        if ($myImage && $myImage->exists()) {
            $fields->addFieldToTab(
                'Root.Main',
                SetImageFocusField::create('MyImageFocus', 'Select area that should always be visible', $myImage)
            );
        }

        return $fields;
    }

}
```

## Requirements

See [composer.json](composer.json) for details.

### Suggested modules

See [composer.json](composer.json) for details.

## Installation

```shell
composer require sunnysideup/set-focus-point-from-anywhere
```

### Configuration

In the `_config` folder you will find the `set-focus-point-from-anywhere.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

1. copy these `set-focus-point-from-anywhere.yml.example` files into your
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
