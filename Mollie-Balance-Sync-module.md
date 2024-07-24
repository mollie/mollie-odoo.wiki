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

Open Accounting > Configuration > Journals and create new journal with type bank.

Fill the API key and select Bank feeds to Mollie Balance Synchronization. 

![image](https://github.com/user-attachments/assets/e8d30271-62c4-4d13-94ae-534afdc24c35)

Do the initial sync.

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
