# Introduction
In order to use Turbonomic Webhooks with SendGrid, the following prerequisites must be configured. This outlines the bare-minimum steps required to integrate Turbonomic Webhooks with SendGrid. For more advanced usage of SendGrid, please refer to their [docs](https://docs.sendgrid.com/).
- Create a SendGrid Account
- Generate your SendGrid API key
- Create a Dynamic Template

# Create a SendGrid Account
1. If you don't already have one, configure a SendGrid account. This can be done via IBM Cloud or via SendGrid. In these instructions we'll setup SendGrid via IBM Cloud and use the free tier which allows you send 3000 emails/month. 
   1. Login to IBM Cloud and navigate to: https://cloud.ibm.com/catalog/infrastructure/email-delivery 
   2. Click `Create`, provide an email address and choose the Free Package. Click `Create` again.
      <img src="https://github.com/turbonomic/orchestration/assets/30292381/8071821c-56d4-42a2-9253-f49ccc036c5c" width="800">
   3. From the [`Email Delivery` page](https://cloud.ibm.com/classic-gen1/emaildelivery), click the `Vendor Portal` link to login to your SendGrid account.

# Generate your SendGrid API key

