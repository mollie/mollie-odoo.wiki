- [General](#general)
- [Installation](#installation)
- [Quick Start Configuration](#quick-start-configuration)
- [Set up a different payment journal for each payment method](#set-up-a-different-payment-journal-for-each-payment-method)
- [Configure vouchers](#configure-vouchers)
- [How to refund](#how-to-refund)
- [How to set up single-click credit card payments](#How-to-set-up-single-click-credit-card-payments)
- [Manually upgrade module](#Manually-Upgrade-Module)
- [Maintenance and Support](#maintenance-and-support)

## General
The Mollie Odoo standard features have been integrated in native Odoo as of V15. 
Here you can find information about how to install, update and configure the Mollie Balance Sync extension into your Odoo environment.  
Please always use the appropriate version for your database version.  
Currently supported versions are:
* V17
* V16

## Installation
To install this module on Odoo, you need to:  

Download the module and add it to your Odoo addons folder or click the ‘deploy on Odoo.sh’ button on the Odoo app store. The name of the module is payment_mollie_official. 

The module needs the python dependency “mollie-api-python”. On Odoo.sh add the requirements.txt file to the root of your project or install the dependencies by running this command on your server: “pip3 install -r requirements.txt”.  

Afterward, log on to your Odoo server and go to the Apps menu. Turn on debug mode and update the list by clicking on the "Update Apps List" link. Now install the module mollie_balance_sync by clicking on the install button.

_Note: Should you encounter a '500 internal server error' please refer to section [Manually upgrade module](#Manually-Upgrade-Module)_


## Quick Start Configuration
Open Sales > Configuration > Payments > Payment Providers.  

Select the Mollie instance.

Fill in the API keys and credentials. To generate these, you need to configure an organisation token in the Mollie Dashboard, under the Developers menu:

Here, you need to create a token.

<img width="1710" alt="image" src="https://github.com/user-attachments/assets/b5309012-93fe-4195-8349-540aef4fd067">

Set the following checkboxes and create the token:

<img width="898" alt="image" src="https://github.com/user-attachments/assets/02f49aaa-c912-48e3-809b-6b9e05efb07c">

Copy the Organisation token. !This is the only time that you can copy it!

<img width="1710" alt="image" src="https://github.com/user-attachments/assets/ef6c7dca-ca66-4938-ac36-9960fcde5ce7">







Copy the Live & Test API key into the appropriate fields in Odoo. Copy the Profile ID as well if you want to accept credit card payments. This is mandatory as the Mollie module is using Mollie Components during checkout.

<img width="1710" alt="image" src="https://github.com/user-attachments/assets/29811f74-b4c4-4696-bf58-fc80df7ffbfa">
<img width="763" alt="image" src="https://github.com/user-attachments/assets/520370c0-af29-466a-b95a-264e22589641">


Click on Configuration tab and click on sync payment method button. This will fetch the activated payments that are active on the dashboard. Supported payment icons are fetched or downloaded from the Mollie API automatically.


_Note: if changes are made on the Mollie dashboard, the changes will only reflect in Odoo after the Sync Payment methods is clicked again._

<img width="1710" alt="image" src="https://github.com/user-attachments/assets/59363647-4834-41cf-8ef1-81dc3d111dd9">


The last mandatory setting is to set the default Journal that will be used for the payment transactions. We strongly recommend creating a separate journal for Mollie.

<img width="1710" alt="image" src="https://github.com/user-attachments/assets/1b22393a-7f6d-435a-b9f1-13cafdb14649">


Move the State of the payment provider to ‘Enabled’ and you are good to go! From now on you can accept payments on your webshop or send out payment links.

<img width="470" alt="image" src="https://github.com/user-attachments/assets/ef93ea16-621b-41cf-b392-434629f5258b">

 
## Set up a different payment journal for each payment method
Mollie is able to specify the journal on which the payments will be booked per payment method. This makes it easier to reconcile the payments within the correct journal. In this example we will set up a different journal for Paypal.

To set this up in the mollie gateway we should first set up our payment journals.
Open the invoicing or accounting App. Click on the Configuration / Payments journals.

<img width="1710" alt="image" src="https://github.com/user-attachments/assets/d6d7dd5f-66df-40a9-a749-a817c3e1ac3f">

In this example we will create a new journal “Paypal”.
Once this is done, you can set the journal on the desired payment method in the Mollie payment provider module.

![payments module7](https://user-images.githubusercontent.com/59664044/114063386-d622fc00-9898-11eb-9a94-c8562f52a175.png)

That’s it, now all paypal payments will be set on the correct journal, which will make it easier to reconcile the paypal invoices later.

## Configure vouchers
With Mollie it is possible to accept vouchers as a payment method.  To be able to do this we need to let Mollie know which products we are selling. This can be handled on category level or on product level.

To set the type of voucher on category level go to Invoicing / Configuration / Payment Acquirers and choose Mollie.  
Open the tab Voucher Configuration and set the corresponding category to match the correct voucher type.  

![payments module8](https://user-images.githubusercontent.com/59664044/114063388-d6bb9280-9898-11eb-8694-f056f3dc84b5.png)

_Note: only 1 category can be matched with 1 voucher type._

To set the voucher type on a product. Open the product template and set the voucher type.

![payments module9](https://user-images.githubusercontent.com/59664044/114063391-d7ecbf80-9898-11eb-8681-94f54aaddeef.png)

_Note: the voucher type on the product will overrule the product type set in the category in case there is a conflict._  

## How to refund
### Standard method
It is possible to refund your customer directly within Odoo.  This is handled by credit notes. Any credit note that is created from a sales order or invoice that was paid with Mollie will show an extra option:

![payments module10](https://user-images.githubusercontent.com/59664044/114063395-d91dec80-9898-11eb-86ad-dfad0b973786.png)

When clicking the button. The pop up will ask you to refund the amount equal to the invoice. If a part of the invoice is non refundable, then the maximum amount refundable will be set.
In this example 10€ was paid with a voucher, which is not refundable:

![payments module11](https://user-images.githubusercontent.com/59664044/114063399-d9b68300-9898-11eb-968d-c2210ddb2522.png)

Clicking the create payment button will immediately refund the customer. 

### Refund without credit note

There is another way to refund a payment directly, however, the system will not generate a credit note. The credit note will have to be generated manually.

On the payment itself there is a button 'refund'

![image](https://user-images.githubusercontent.com/57197399/148798146-ad68d2f7-e0d9-4d37-84a5-086e1de875cc.png)

Clicking the refund button will allow you to select your refund amount

![image](https://user-images.githubusercontent.com/57197399/148798223-31110746-1041-4113-9761-181caf5d18a9.png)



## How to add new translations for payment methods
When you have added a new language in Odoo the payment method translations are not updated by default.
Go to your payment acquirers > payment methods and sync the payment methods

![image](https://user-images.githubusercontent.com/57197399/135591494-110584ce-ede6-43b4-94a7-c1a4abb1926c.png)

If you want to personalize the translation, click edit and the default language will appear in the right upper corner of the title of the payment method. Clicking this will allow you to change the proposed translations.

![image](https://user-images.githubusercontent.com/57197399/135617710-078f2ecf-3f0b-4239-bb29-2d29748f6e39.png)


## How to add new icons for payment methods
When you want to add new payment icons to a payment method you can search for them in the dropdown or click search more for a more elaborate list. If the required payment icon is not in the list, sync your payment methods again to refresh the list with the most recent icons.

![image](https://user-images.githubusercontent.com/57197399/135593980-82bb15ab-668b-4d4c-9c38-da2dc1b1fc0b.png)

![image](https://user-images.githubusercontent.com/57197399/135594451-58e66a45-802e-4515-b3ec-ce52beeb49a0.png)

_Note:_ When the payment icons are outdated or the icons of a previous payment provider are still stored there is a way to refresh the look of the icons. To refresh the icons you need to enable the developer mode in odoo (1). 
Go to Configuration > Payment icons (2)
Delete Select all (applicable) icons (3)(4)

![image](https://user-images.githubusercontent.com/57197399/150796599-5c5e93d2-6365-4afe-808a-c6994b60c2cb.png)

![image](https://user-images.githubusercontent.com/57197399/150796699-fc72eb02-4bb9-4bf1-9980-929166a5d88d.png)

Delete the mollie payment methods (5)
Resync the payment methods (6)

![image](https://user-images.githubusercontent.com/57197399/150797344-c9ff929a-30d3-4d0b-b114-46b134d27465.png)



## How to configure extra fees
If you want to add additional fees for payments through Mollie you can configure them under 'Payment Acquirers > Mollie > Tab Fees'.
There is a possibility to distinguish between fixed or variable fees for both domestic and international payments. Setting up both fixed and variable fees together is supported. Your personal fee will be added to the total payment fee.

![image](https://user-images.githubusercontent.com/57197399/135595269-b61b764c-b96a-40fe-a331-3f73d6e9ace6.png)

Check the box for add extra fees.
4 fields will appear to configure the specific fees.
Note that variables fees are percentage based.

## How to set up single-click credit card payments
If you want to enable single-click credit card payments through Mollie you can configure them under 'Payment Acquirers > Mollie > Tab Credentials'. Enable the checkbox 

![image](https://user-images.githubusercontent.com/57197399/148792364-13d35944-2df9-4ba2-94e8-f40b0ebeef06.png)

This will enable the user to use saved cards on file or enter a new card.
![image](https://user-images.githubusercontent.com/57197399/148794619-7f1789bb-ced0-4ebc-b77d-c6ae459920f8.png)
The user can also opt to save their card details.
![image](https://user-images.githubusercontent.com/57197399/148795314-ac729037-89b5-42de-b2c2-b5831152fce4.png)

## Manually Upgrade Module
Whenever there is a deployment on an odoo server, the impacted module(s) need(s) to be reloaded.
Sometimes the web view is affected and it is not possible for the user to do the update through the GUI.

![image](https://user-images.githubusercontent.com/57197399/150821164-48bf5cb5-0d37-41ea-a41f-fead2e8691e0.png)

In this case please navigate to the Editor in your odoo.sh cockpit

![image](https://user-images.githubusercontent.com/57197399/150816527-d26dc2bd-f416-4fca-86c2-c12e84f187dc.png)
![image](https://user-images.githubusercontent.com/57197399/150820711-dc5d7b3f-74ac-492d-9623-7f6fbe6ffcdc.png)
![image](https://user-images.githubusercontent.com/57197399/150820768-57a42d91-b641-4791-91ab-ff6f430effca.png)

Or if you feel comfortable with Shell commands you can also try this command as an alternative

`$ odoo-bin -u payment_mollie_official --stop-after-init`

![image](https://user-images.githubusercontent.com/57197399/150976061-12ccdcd5-981b-4447-b296-bf7d078c11d1.png)


## Maintenance and Support
### V15 (standard functions)

Mollie standard futures are included in native Odoo. 
For troubleshooting please consult: https://www.odoo.com/documentation/15.0/applications/general/payment_acquirers/mollie.html?highlight=mollie#mollie

### V14 (and advanced extensions V15)

For support please contact Mollie support by mail support@mollie.com.    
This module is maintained by Applix.    
[www.applix.be](www.applix.be)  
[odoo@applix.be](mailto:odoo@applix.be)  
