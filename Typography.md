# Typography

The majority of the implementation for the typography has remained the same, see [gov.uk-typography](https://design-system.service.gov.uk/styles/typography/) for a full reference.

Changes that have been made:
* The default font-family is now: `Public Sans`
* The default bold font weight is now: `800`
* An additional class has been added for paragraph text: `smbc-body`, that extends `govuk-body`, with a `line-height` of `1.5` for desktop and mobile.

We've done some research on the GOV.UK design system and it seems they have a different set of rules for IAG/start pages and forms. This means that we have to adapt the current rules around headings H1, H2 and H3 for form designs. In order to match what GOV.UK do within there forms, we need to override the font size to:

* H1: "-l" = 36pt
* H2: "-m" = 24pt
* H3: "-s" = 19pt 

It's good to note that the full GOV.UK typography scale goes from 14px up to 80px on large screens. These headings sizes could be overridden to mostly be used on IAG and start pages:

* govuk-!-font-size-80
* govuk-!-font-size-48
* govuk-!-font-size-36
* govuk-!-font-size-27
* govuk-!-font-size-24
* govuk-!-font-size-19
* govuk-!-font-size-16
* govuk-!-font-size-14

## My Account

For the My Account homepage, Log in page and Sign up page, the heading sizes are:

### My Account homepage
* Heading: 'Log in to My Account' - H1: "-xl" = 48px
* Heading: 'Sign up for My Account' - H2: "-l" = 36px

### Sign up page
* Heading: 'Sign up for My Account' - H1: "-xl" = 48px
* Heading: 'How we use your data' - H2: "-l" = 36px
* Heading: 'With My Account you can:' - H2: "-l" = 36px

### Log in page
* Heading: 'Log in to My Account' - H1: "-xl" = 48px