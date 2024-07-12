- [General](#general)
- [Installation](#installation)
- [Quick Start Configuration](#quick-start-configuration)
- [2 Possible Scenarios](#2-possible-scenarios)
- [Enable automatic sync](#enable-automatic-sync.)
- [Maintenance and Support](#maintenance-and-support)

## General 
The Mollie Odoo standard features have been integrated in native Odoo as of V15. 
Here you can find information about how to install, update and configure the Mollie Payment Gateway extension into your Odoo environment.

Please always use the appropriate version for your database version.

Currently supported versions are:
* V17
* 	V16
*	V15
* V14
* 	V13
*	V12


## Installation

To install this module on Odoo, you need to:

Download the module and add it to your Odoo addons folder or click the ‘deploy on Odoo.sh’ button on the Odoo app store. The name of the module is mollie_shipment_sync

Afterward, log on to your Odoo server and go to the Apps menu. Turn on debug mode and update the list by clicking on the "Update Apps List" link. Now install the module mollie_shipment_sync by clicking on the install button.

## Quick Start Configuration

Installing this module will enable users to update the quantity information that was delivered to the customer. This is needed for Klarna (to confirm that the goods are delivered and to release the payment). With this module there is no need to go to the Mollie dashboard and to manually release the payment. No pre-configuration is needed. Just install the module and start using it.


## 2 Possible Scenarios

 **Scenario 1: without Inventory module.**

***


When the inventory module of Odoo is not installed. It is possible on the sales order to update the delivered quantity manually. To do so edit the sales order and just update the quantity accordingly.

<img width="1710" alt="image" src="https://github.com/user-attachments/assets/d9a63f0c-3a9d-4dea-b206-2c578acb1cd7">

 
Save the sales order and click “Sync shipment”. Mollie will be updated and the payment will be released.


 **Scenario 2: with the inventory module.**

***


In this case the delivered quantity is non-editable on the sales order. Just confirm the delivery slip following the standard Odoo flow. Once the delivery slip is confirmed, go to the sales order and click “Sync shipment”. This will update the information on the Mollie dashboard and release the payment of that order.

## Enable automatic sync.
To avoid having to click the “Sync shipment” button every time we are shipping products, we have the option to enable automatic synchronization. To enable this go to the payment provider and enable the option “Mollie Auto Sync Shipment”. This will run a cron job every hour.

<img width="1710" alt="image" src="https://github.com/user-attachments/assets/7602bd08-435e-429d-b72d-b6515a6e7bd7">
 
You can change the time between 2 synchronizations by adjusting the scheduled action “Mollie: sync shipment data”. 

To do so go to debug mode.  
Navigate to Settings / Technical / Scheduled Actions / Mollie: sync shipment data and adjust the settings according to your preferences:

<img width="1710" alt="image" src="https://github.com/user-attachments/assets/774b1edf-0c81-4b30-a8b9-074690126151">
 
## Maintenance and Support
### V17 (standard functions)

Mollie standard futures are included in native Odoo. 
For troubleshooting please consult: https://www.odoo.com/documentation/17.0/applications/general/payment_acquirers/mollie.html?highlight=mollie#mollie

### V15 & V16 (and advanced extensions V17)

For support please contact Mollie support by mail support@mollie.com.    
This module is maintained by Droggol.    
[www.droggol.com](https://www.droggol.com)  
[odoo@droggol.be](mailto:odoo@droggol.be)  


