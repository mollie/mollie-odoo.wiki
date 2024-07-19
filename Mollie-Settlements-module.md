- [General](#general)
- [Installation](#installation)
- [Quick Start Configuration](#quick-start-configuration)
- [Maintenance and Support](#maintenance-and-support)

## General
The Mollie Odoo standard features have been integrated in native Odoo as of V15. 
Here you can find information about how to install, update and configure the Mollie Settlement module extension into your Odoo environment.

Please always use the appropriate version for your database version.

Currently supported versions are:
* V16
* V15
* V14
* V13

## Installation

To install this module on Odoo, you need to:

Download the module and add it to your Odoo addons folder or click the ‘deploy on Odoo.sh’ button on the Odoo app store. The name of the module is mollie_account_sync 

Afterward, log on to your Odoo server and go to the Apps menu. Turn on debug mode and update the list by clicking on the "Update Apps List" link. Now install the module mollie_account_sync by clicking on the install button.

## Quick Start Configuration

First off, we need to create an organization token on the Mollie portal. Open the portal and go to organization tokens.

![image](https://user-images.githubusercontent.com/59664044/114076687-3d47ad00-98a7-11eb-87d8-f9f053d47c32.png)

Create an organization token with READ rights on all available options.  
Copy the created token and keep it somewhere safe.

_Note: you cannot see the organisation token a second time on the Mollie backend. So it’s a good idea to store this token in a safe place for future usage_

In the next step we will configure the journal to start synchronizing the settlement as statements: Open Accounting/Invoicing > Configuration > Journals

![image](https://user-images.githubusercontent.com/59664044/114076810-623c2000-98a7-11eb-9669-e020bcba878d.png)

Select the Mollie journal with which you want to synchronize the settlements.  
Select “Mollie Synchronisation” under bank feeds and paste the organization token in the appropriate placeholder.

![image](https://user-images.githubusercontent.com/59664044/121893173-f601f080-cd1d-11eb-9325-29face4d1660.png)
 
That’s it. You can start synchronizing your settlements as bank statements to Odoo. Just click the button “Sync Mollie” and select the statements to synchronize:

![image](https://user-images.githubusercontent.com/59664044/114076964-8ef03780-98a7-11eb-8272-6274b3b21ee9.png)

## Maintenance and Support
### V16 (standard functions)

Mollie standard futures are included in native Odoo. 
For troubleshooting please consult: https://www.odoo.com/documentation/15.0/applications/general/payment_acquirers/mollie.html?highlight=mollie#mollie

### V15 and V14 (and advanced extensions V16)

For support please contact Mollie support by mail support@mollie.com.    
This module is maintained by Droggol.    
[www.droggol.com](www.droggol.com)  
[odoo@droggol.be](mailto:odoo@droggol.be)  
