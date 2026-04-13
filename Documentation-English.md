# Deutsche Post Direkt *ADDRESSFACTORY* for Shopware 6

The *ADDRESSFACTORY* system of Deutsche Post Direkt allows you to have your address data corrected, enriched and cleansed of duplicates by Deutsche Post Direkt. 

The module *ADDRESSFACTORY* for Shopware 6 allows you to automatically analyze and correct shipping addresses in your shop system using the service of Deutsche Post Direkt.

## Table of contents

[[_TOC_]]

## Hints for using the Module

### Login credentials

The module communicates with the service *ADDRESSFACTORY DIRECT* by Deutsche Post Direkt. To use this service, login credentials are required. You must obtain valid credentials from Deutsche Post Direkt.

More Information: https://www.deutschepost.de/en/d/deutsche-post-direkt/addressfactory.html

The module does not have a sandbox mode. Access data are required in any case.

### Installation

Install the module according to the instructions from the file *README.md* which you can find in the module package. It is very important to follow all steps exactly as shown there. Do not skip any steps.

You can find system requirements information in these files in the module package:

- `README.md`
- `composer.json`

If in doubt: the version information in the file *composer.json* supersedes any other information.

### Uninstallation

To uninstall the module, follow the steps described in the file *README.md* which you can find in the module package.

## Configuration

The configuration in the Shopware 6 admin panel can be found here:

```
Settings → System → Plugins → Deutsche Post Direkt Addressfactory → … → Config
```

In this configuration section, the following settings can be made:

### ADDRESSFACTORY Credentials

- *Api User*: Enter the user name which you received from Deutsche Post Direkt, see [Login Credentials](#login_credentials).
- *Api Password*: Enter the password for the above user.
- *Configuration Name*: Enter the name of the desired synchronization configuration that you have received from Deutsche Post Direkt here.
- *Client ID*: If you want to assign the API requests of this module to a specific client, enter the username of the client here.
- *Test API Access*: Do a test API request with the currently input credentials to check their validity.

### Automatic Analysis Settings

- *New Orders*: Decide whether the order address analysis should only be performed manually, automatically via Cron or automatically on order placement. It will always be possible to perform analyses manually as well.

> Only use the option "Analysis on Order placement" if problems occur in connection with "Analysis via Cron". Please contact our [support](#Technical_support) first.

- *Auto-Cancel Undeliverable Orders*: If activated, undeliverable orders are automatically cancelled after the address analysis.
- *Automatically Update Shipping Address*: If activated, the order shipping address is automatically corrected after the address analysis (if available).

## Module usage

The module provides a separate column *Deliverability Status* in the Orders Overview in the admin panel.

The possible entries are:

- Not checked (manual analysis or no German address)
- Pending (only for "Analysis via Cron")
- Undeliverable
- Deliverable
- Possibly deliverable
- Correction recommended
- Address corrected
- Analysis failed

### The ADDRESSFACTORY DIRECT info box

The *ADDRESSFACTORY DIRECT* info box is the central point for the functions of the *Addressfactory* module for individual orders. Navigate to the order details page to find the info box. 

```
Orders → Overview → Actions → View
```

You will find the *ADDRESSFACTORY DIRECT* info box below the shipping address. If an *ADDRESSFACTORY* analysis has already been performed, the results are displayed here. 

This includes the following elements:

First you will see a summary of the likelihood of delivery in the form of a deliverability-*score*. These are the possible *scores* and their meaning:

Address deliverable*: The address is deliverable, the recipient is known to *ADDRESSFACTORY*
- *Possibly deliverable*: The address is technically correct, but the recipient is not known to *ADDRESSFACTORY*
- *Address undeliverable*: The address is not valid / does not exist or the person is not devilerable at this address
- *Correction recommended*: *ADDRESSFACTORY* has made significant changes at this addresss

Below this, you will see a list of information relevant to deliverability, if available. This data is compiled from the status keys of the *ADDRESSFACTORY* analysis. If you want to see the underlying key, hold your mouse cursor over an entry for a moment.

If available, a preview of the shipping address corrected by *ADDRESSFACTORY* is displayed below. Changes to the original address are highlighted in color. Click the button "Auto-correct address" if you want to include this corrected address in your Shopware order.

The info box also contains further actions. Here you can quickly cancel the order.

#### Automatic analysis

The address analysis is automatically performed on order placement. If you have activated all options in the [Configuration](#addressfactory_direct_settings):

- the address is automatically corrected if possible, (Note: A flash message on the success page will inform the customer that the address has been amended.)
- the order is cancelled if undeliverable.

If you have not activated automatic correction or cancelling, you can do this [manually](#manual_address_analysis).

#### Analysis via Cron

You can have the shipping addresses of all new incoming orders automatically analyzed and updated every 5 minutes according to the [configuration](#addressfactory_direct_settings).
It is recommended to keep an eye on the Shipping Address Check Status to avoid an accumulation of failed analyses.

### Manual address analysis


Navigate to the order details page to analyze the shipping address of an individual order.

```
Orders → Overview → Actions → View
```

You will find the *ADDRESSFACTORY DIRECT* info box below the shipping address.

Click the *Perform Address Check* button to perform the analysis.

The result of the *ADDRESSFACTORY* analysis is then displayed in the info box. You now have these options:

- transfer a possible suggestion from *ADDRESSFACTORY* into your Shopware system, or
- cancel the order.

You can also use the Orders Overview quick action to to analyze an order.

## Data Protection / GDPR

The module transmits personal customer data to the Deutsche Post Direkt *ADDRESSFACTORY DIRECT* web service to perform the address analysis.

The transmitted data is the shipping address including first name, last name, street, house number, postal code and city.

Deutsche Post Direkt provides the services of the ADDRESSFACTORY product family as a processor in accordance with Art. 28 GDPR. For this purpose, Deutsche Post Direkt will conclude a separate Agreement on Commissioned Data Processing pursuant to Article 28 GDPR.

## Troubleshooting

The *Deliverability Status* column in the Ordes Overview and the *Adressfactory Direct* info box on the order details page indicate if an address analysis has failed.

You can find the cause of the error in the Shopware log directory in the log file (`var/log/postdirekt_addressfactory.log`).

## Technical Support

If you have questions or encounter problems, please take a look at the Support Portal (FAQ) first:

[postdirekt.support.netresearch.de](http://postdirekt.support.netresearch.de/)

If the problem cannot be resolved, you can [contact the support team](http://postdirekt.support.netresearch.de/support/tickets/new) via the Support Portal or send an email to <postdirekt.support@netresearch.de>
