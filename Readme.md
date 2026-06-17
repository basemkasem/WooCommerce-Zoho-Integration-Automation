# WooCommerce to Zoho CRM Integration

## Overview

This project implements an automated integration between a local WooCommerce store and Zoho CRM using Deluge.

The integration periodically retrieves orders from WooCommerce and creates or updates customer records in Zoho CRM. For each order, a corresponding Deal is created in Zoho CRM.

![alt text](Screenshots/Screenshot_٢٠٢٦٠٦٠٦_١١٥٠٣٤.png)

## Objectives

- Retrieve customer order data from WooCommerce

![alt text](Screenshots/Screenshot_٢٠٢٦٠٦٠٦_١١٤٥٥٩.png)

- Create or update Contacts in Zoho CRM

![alt text](Screenshots/Screenshot_٢٠٢٦٠٦٠٦_٠٩٢١١٧.png)

- Create Deals associated with customer orders

![alt text](Screenshots/Screenshot_٢٠٢٦٠٦٠٦_٠٩٤٣٤٨.png)

- Demonstrate authentication and API integration concepts

![alt text](Screenshots/Screenshot_٢٠٢٦٠٦٠٦_١١٥٣١٩.png)

- Automate the synchronization process using a scheduled Deluge function

## Technologies Used

- WordPress (LocalWP)
- WooCommerce REST API
- Zoho CRM
- Deluge (Zoho Scripting Language)

## Authentication

### WooCommerce

WooCommerce order data is accessed through the WooCommerce REST API.

Authentication uses:

- LocalWP Live Link Basic Authentication (username and password).
- WooCommerce Consumer Key/Secret.

![alt text](Screenshots/Screenshot_٢٠٢٦٠٦٠٦_٠٢١٦١٠.png)

### Zoho CRM

Zoho CRM access is authorized through a Zoho CRM Connection configured within Zoho.

The connection uses OAuth 2.0 authorization and grants access to the required CRM modules:

- Contacts
- Deals

Once authorized, Deluge CRM functions can securely interact with Zoho CRM without manually managing access tokens.

## Integration Workflow

1. The scheduled Deluge function runs every 2 hours (due to the acount trial version constraint).
2. The function retrieves WooCommerce orders through the REST API.
3. Customer information is extracted:
   - First Name
   - Last Name
   - Email Address

4. The script searches Zoho CRM for an existing Contact using the customer's email address.
5. If the Contact does not exist, a new Contact is created.
6. A Deal is created in Zoho CRM containing:
   - Deal Name
   - Order Amount
   - Related Contact

7. The synchronization result is logged for verification.

## Data Mapping

| WooCommerce        | Zoho CRM           |
| ------------------ | ------------------ |
| billing.first_name | Contact.First_Name |
| billing.last_name  | Contact.Last_Name  |
| billing.email      | Contact.Email      |
| order.id           | Deal.Deal_Name     |
| total              | Deal.Amount        |
| Contact ID         | Deal.Contact_Name  |

## Automation

The integration is configured as a scheduled Deluge function that executes every 2 hours and processes available WooCommerce orders.

[The Deluge automation Code](OrderMappingFunction.txt)

## Testing

Testing was performed using:

- Sample WooCommerce products
- Test customer orders
- Zoho CRM Contacts module
- Zoho CRM Deals module

Verification included:

- Successful retrieval of WooCommerce orders
- Contact creation and update logic
- Deal creation in Zoho CRM
- Validation of synchronized customer information

## Limitations

- Product line items are not stored individually in CRM.
- Automatic CRM update after new or updated orders is not implemented.
- The implementation is intended for demonstration and learning purposes.

## Conclusion

The integration successfully demonstrates communication between WooCommerce and Zoho CRM using REST APIs, scheduled automation, data mapping, and OAuth-authorized CRM access.
