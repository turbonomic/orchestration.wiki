# Introduction
In order to use Turbonomic Webhooks with SendGrid, the following prerequisites must be configured. This outlines the bare-minimum steps required to integrate Turbonomic Webhooks with SendGrid. For more advanced usage of SendGrid, please refer to their [docs](https://docs.sendgrid.com/).
- Create a SendGrid Account
- Generate your SendGrid API key
- Create a Dynamic Template

# 1. Create a SendGrid Account
> If you don't already have one, configure a SendGrid account. This can be done via IBM Cloud or via SendGrid. In these instructions we'll setup SendGrid via IBM Cloud and use the free tier which allows you send 3000 emails/month. 
1. Login to IBM Cloud and navigate to: https://cloud.ibm.com/catalog/infrastructure/email-delivery 
2. Click `Create`. 
3. Provide an email address and choose the Free Package. Click `Create`.
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/8071821c-56d4-42a2-9253-f49ccc036c5c" width="800">
3. From the [`Email Delivery` page](https://cloud.ibm.com/classic-gen1/emaildelivery), click the `Vendor Portal` link to login to your SendGrid account.

# 2. Generate your SendGrid API key
1. In the SendGrid portal, go to `Email API` > `Integration Guide` > `Web API` > `Choose`
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/09ff17d3-e803-499e-986d-524c37be70ab" width="800">
2. When asked to "Choose the language you want to use," locate `cURL` and select `Choose`
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/dfc8d8c3-0977-4bde-b172-37d0b5a5facd" width="800">
3. In section 2, provide a name for your API Key. Click `Create Key`
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/65ede5b0-3889-4f45-8656-cf5de85b8566" width="800">
4. **Record your API key for use later on.**
5. To verify your SendGrid API is working, follow instructions in section 4 to `Run the code`. Then click `Next: Verify Integration`

# 3. Create a Dynamic Template




