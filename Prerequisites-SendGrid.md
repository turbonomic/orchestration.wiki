# Introduction
In order to use Turbonomic Webhooks with SendGrid, the following prerequisites must be configured. This outlines the bare-minimum steps required to integrate Turbonomic Webhooks with SendGrid. For more advanced usage of SendGrid, please refer to their [docs](https://docs.sendgrid.com/).
- Create a SendGrid Account
- Generate your SendGrid API key
- Create a Dynamic Template

# 1. Create a SendGrid Account
> If you don't already have one, configure a SendGrid account. This can be done via IBM Cloud or via SendGrid. In these instructions we'll setup SendGrid via IBM Cloud and use the free tier which allows you send 3000 emails/month. 
1. Login to IBM Cloud and navigate to: https://cloud.ibm.com/catalog/infrastructure/email-delivery 
2. Click `Create`. 
3. Provide an email address and choose the Free Package. Click `Create`.<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/8071821c-56d4-42a2-9253-f49ccc036c5c" width="800">
3. From the [`Email Delivery` page](https://cloud.ibm.com/classic-gen1/emaildelivery), click the `Vendor Portal` link to login to your SendGrid account.

# 2. Generate your SendGrid API key
1. In the SendGrid portal, go to `Email API` > `Integration Guide` > `Web API` > `Choose`<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/09ff17d3-e803-499e-986d-524c37be70ab" width="800">
2. When asked to "Choose the language you want to use," locate `cURL` and select `Choose`<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/dfc8d8c3-0977-4bde-b172-37d0b5a5facd" width="800">
3. In section 2, provide a name for your API Key. Click `Create Key`<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/65ede5b0-3889-4f45-8656-cf5de85b8566" width="800">
4. **Record your API key for use later on.**
5. To verify your SendGrid API is working, follow instructions in section 4 to `Run the code`. Then click `Next: Verify Integration`

# 3. Create a Dynamic Template
1. Go to `Email API` > `Dynamic Templates` > `Create a Dynamic Template`<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/5fd219cc-1dd9-4e75-98cd-19f6c37e1104" width="800">
2. Provide a name for your template. In this example, name it `TurboResizeEmail` > Click `Create`<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/cfa9b8d5-1478-4a24-a754-ac4cdcb9b2df" width="400">
3. Locate the template you just created and click `Add Version`<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/3690abc5-cdf2-4947-87c1-2beb1f5852ea" width="800">
4. Hover over `Blank Template` and click `Select`<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/38dab3ac-5c21-44e7-812a-b83b03d6038b" width="250">
5. Locate `Design Editor` and click `Select`<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/28bd747e-1e6e-4dd1-8d93-54a051741703" width="800">
6. In the Dynamic Version Settings, provide a Version Name. In the `Subject` field, write: `Turbonomic: VM Resize Notification - {{displayName}}`<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/07aa0faa-b0c5-4c36-a236-e87f2ef24403" width="350">
7. Click on the `Build` tab and click/drag the `Text` box onto the template page.<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/21e9f558-bb09-4c44-953b-916fb17c4aa4" width="350">
8. Paste the following text into the text box. This is an example template for executing [On-Prem VM Resize](https://github.com/turbonomic/orchestration/wiki/Webhook-SendGrid-Examples#on-prem-vm-resize) actions in Turbonomic. 
   ```
   Your VM, {{displayName}}, has been resized from {{currentValue}} {{valueUnits}} to {{newValue}} {{valueUnits}}. You can review its utilization here: https://{{turboUrl}}/app/index.html#/view/main/{{uuid}}/details

   Details:
     - Status: {{actionState}} via {{actionMode}} by {{userName}} at {{updateTime}}
     - Instance: {{displayName}}
     - Details: {{details}}
     - Reason: {{risk_subCategory}}
     - Commodity: {{risk_reasonCommodities}}
   ```
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/82036216-ab45-48c2-9568-b64a1a7eab9d" width="800"><br>
9. At the top, click `Save`. And click back arrow at the top to return to the `Dynamic Templates` page.
10. Expand the template, and make note of the Template ID. You will use this Template ID in the Turbonomic Webhook wherever you see the variable `<SENDGRID_DYNAMIC_TEMPLATE_ID>`<br>
    <img src="https://github.com/turbonomic/orchestration/assets/30292381/642ad4ab-7be0-42d3-841b-07987006aaf7" width="800">
11. Lastly, to complete the SendGrid setup, navigate to `Settings` > `Sender Authentication` > Click the `Verify a Single Sender` button. This will verify ownership of a single email address to use as a sender in the Turbonomic webhook wherever you see the variable `<FROM_EMAIL_ADDRESS>`<br>
    <img src="https://github.com/turbonomic/orchestration/assets/30292381/208cd029-40ff-4dee-b056-6fe4148cc00e" width="400">
12. You can now test the example by adding the [`On-Prem VM Resize`](https://github.com/turbonomic/orchestration/wiki/Webhook-SendGrid-Examples#examples) action webhook to Turbonomic. 



