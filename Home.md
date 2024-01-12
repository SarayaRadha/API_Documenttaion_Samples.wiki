
# Sample CMS API Documentation

## Introduction of API
API documentation is a technical content deliverable, which contains instructions about how to access the API, authorize, and effectively use and integrate with an API. It’s kind of a manual containing all the information required to work with the API, with details about the functions, resources, request and response parameters, return types, and more. 

## Overview of Card Management System (CMS)
Card Management Suite is a comprehensive state-of-the-art card issuance and management system that can manage multi-application EMV smart cards and magnetic stripe cards. It is a one-stop-shop to manage the end-to-end life cycle of cards from application processing to reissuance or account closure. It is a robust and secure suite that enables issuers to create various programs/products for debit, credit, and prepaid cards.

## How to Access with API
To connect with the API, you need to use the https//:api.cmssample.com URL. You need to register for an account to get full access.

## API Authentication 
Follow the below procedure to authorize and authenticate yourself.
### Get API Key
1. Log on to the **CMS Account**.
1. Open the **Developer Mode** and select the respective **API folder**.
1. Search for the **API keys** folder.
1. Copy your **Secret key**.

### New Environment
1. Log on to the **Postman** application.
1. Go to the **Collection **menu and add the new **APIs** to the collection.
1. Create a Fork for the added API to make a copy of it.
1. Go to the Environment menu and create a new environment.
1. Select the **variable** and provide input as "secret_key".
1. In the **Current value**, paste the secret API Key, which you copied.
1. Click **Save**. 
### Postman Authorization
1. Under **Collection** menu click on the forked API collection.
1. Under **Authorization ** tab, you can select the authorization **Type** as **Bearer Token**.
1. In **Token**, type {{secret_key}}
1. Click **Save**.



## List of Requests and Its Parameters

## Responses and Its Parameters 

## List of Errors


