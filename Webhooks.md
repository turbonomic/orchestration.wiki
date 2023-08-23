# Overview
1. [Tips & Tricks](https://github.com/turbonomic/orchestration/wiki/Webhooks#tips--tricks) - Important considerations when implementing webhooks
2. [Examples](https://github.com/turbonomic/orchestration/wiki/Webhooks#examples) - A repository of webhook examples for a variety of different platforms 
3. [Getting Started](https://github.com/turbonomic/orchestration/wiki/Webhooks#getting-started) - A quick guide on how to setup and implement your first webhook.

## Official Documentation
Please reference the official documentation to understand how Turbonomic's webhook functionality works: 
- https://www.ibm.com/docs/en/tarm/latest?topic=policies-webhooks
- https://www.ibm.com/docs/en/tarm/latest?topic=policies-action-orchestration#orchestration_policy_1

***

# Tips & Tricks
1. Identify what platform you’d like Turbo’s webhook to integrate with. Some questions to think about:
   - Does this platform have an API you can make HTTP requests to? If "no", then Turbo cannot integrate its webhook functionality with that platform.
   - In what format does this platform need to receive information?
   - What kind of authentication do you need? Do you need to use custom headers? Helpful examples can be found here: Webhook API Samples (Link TBD)
2. Before integrating with Turbo, test the platform’s API calls using tools like [Postman](https://www.postman.com/downloads/) or [Advanced Rest Client (ARC)](https://install.advancedrestclient.com/home)
   - Can you successfully make API calls to the platform?
3. Begin testing with Turbo
   - Integrate the platform’s API payload into Turbo’s Workflow DTO. This involves escaping characters in the platform’s API payload and can lead to annoying syntactical errors when trying to add to Turbo. Leverage online escaping/unescaping tools. For example, [JSON Escape and JSON Unescape Online Tool](https://codebeautify.org/json-escape-unescape). 
   - Leverage Turbo’s Swagger API for testing:
     - Swagger Documentation: https://www.ibm.com/docs/en/tarm/latest?topic=reference-turbonomic-rest-api-swagger-documentation
     - API Documentation: https://www.ibm.com/docs/en/tarm/latest?topic=documentation-api-reference
     - Access your Turbonomic Swagger Interface: `https://<YourTurboIP>/swagger`
       - Add the webhook: `Workflows > POST /workflows`
       - Test the webhook: `Workflows > POST /workflows/{workflow_Uuid}`
       - Modify the webhook: `Workflows > PUT/workflows/{workflow_Uuid}`
   - Consider which actions you plan on attaching your workflow to
     - If using your webhook on multiple types of actions, ensure the Action DTO for each action has your specified variables, otherwise your webhook will fail. For example, if your Workflows DTO calls for the “cost” of an action (like for a cloud scale action) `$action.stats[0].filters[0].value` but your webhook has been applied to on-prem VMs, then your webhook will fail for those VMs since there is no `$action.stats[0].filters[0].value` in the Action DTO.
   - For advanced uses, review the [Apache Velocity documentation](https://velocity.apache.org/engine/2.3/user-guide.html) for more information. Examples include using a For Loop or If/Else logic.
4. Implementation in Turbo
   - Create a Policy and select your Workflow (webhook) to be used either during Action Generation, Before Execution, Action Execution, or After Execution. 
   - Consider having different webhooks for different action types and different scopes if you plan on referencing unique variables that only exist in certain Action DTOs.

***

# Examples
These webhook examples have been built and maintained by the Turbonomic field organization. Use of these webhooks is *unsupported*.
- [Slack](https://github.com/turbonomic/orchestration/wiki/Webhook-Examples-Slack)
- [SendGrid](https://github.com/turbonomic/orchestration/wiki/Webhook-SendGrid-Examples)
- [Telegram](https://github.com/turbonomic/orchestration/wiki/Webhook-Examples-Telegram)

***

# Getting Started
> A quick guide on how to setup and implement your first webhook.

## 1. Enabling the Webhook Mediation Probe
Make sure the `mediation-webhook` pod is running on your Turbonomic deployment.
1. Modify your deployment. Follow the `OVA Deployment` instructions or `Kubernetes Deployment` instructions based on your deployment type.
   - **OVA Deployment:**
     1. SSH into your Turbonomic instance
     2. Edit the CR file:<br>
        `vi /opt/turbonomic/kubernetes/operator/deploy/crds/charts_v1alpha1_xl_cr.yaml`
     3. Add the following line to your existing `spec` section:
        ```
          webhook:
            enabled: true
        ```
     4. Save and exit the file
     5. Apply the change:<br>
        `kubectl apply -f /opt/turbonomic/kubernetes/operator/deploy/crds/charts_v1alpha1_xl_cr.yaml`
   - **Kubernetes Deployment:**
     1. Edit your running deployment:<br>
        `kubectl edit Xl`
     2. Add the following line to your existing `spec` section:
        ```
          webhook:
            enabled: true
        ```
     3. Save and exit the file.
2. Verify the `mediation-webhook` pod is running and ready:<br>
   `kubectl get pods | grep webhook`

## 2. Adding a Webhook
Adding a webhook is done via the Turbonomic API. We'll use Turbonomic's Swagger API interface to add the webhook.
1. Navigate to the Swagger interface: `https://<YOUR_TURBO_URL>/swagger` or `https://<YOUR_TURBO_URL>/apidoc`<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/9df61254-9eb8-47e2-af6f-3153d0d03e31" width="400">
2. Expand the `Workflows` section and locate `POST /workflows`. Click `Try It Out`<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/653b9d99-cc34-4ac4-9d82-98d7fd16038b" width="600">
3. Paste your webhook payload in the `Body` section. See the [`Examples`](https://github.com/turbonomic/orchestration/wiki/Webhooks#examples) section to use pre-defined webhook payload examples for different platforms.
   - For quick testing you can use [webhook.site](https://webhook.site/) to get a URL endpoint and investigate Turbonomic's action payload (the variables you can reference in your custom webhook).<br>
     <img src="https://github.com/turbonomic/orchestration/assets/30292381/02b3e052-1b12-489a-881f-dcadee6a307a" width="700">
   - Here's a payload example using [webhook.site](https://webhook.site/), you can replace <YOUR_WEBHOOKSITE_URL> with your own.
     ```
     {
         "displayName": "Action Payload To Webhook.site",
         "className": "Workflow",
         "description": "Actions Send to Webhook Endpoint",
         "discoveredBy": {
             "readonly": false
         },
         "type": "WEBHOOK",
         "typeSpecificDetails": {
             "url": "<YOUR_WEBHOOKSITE_URL>",
             "method": "POST",
             "template": "$converter.toJson($action)",
             "authenticationMethod": "NONE",
             "trustSelfSignedCertificates": false,
             "type": "WebhookApiDTO"
         }
     }
     ```
     <img src="https://github.com/turbonomic/orchestration/assets/30292381/3702c36d-03c9-4df5-97e7-842ce7116904" width="600">
5. Click `Execute` to add the webhook to Turbo. Verify the `200` response.<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/2b661e59-783f-4c85-abef-f0a94ca3595b" width="400"> 
6. From the `Response Body` make note of the `uuid` for your webhook. You'll use this value to test your webhook in the next section.<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/38309646-45b2-4c2d-affb-95800a1b771b" width="600">

## 3. Testing a Webhook
You can use Turbonomic's Swagger API page (`https://<YOUR_TURBO_URL>/swagger`) to test your webhook before implementing it on real action execution.
1. Now that you've created a webhook, on the Swagger API page, expand the `Workflows` section and locate `POST /workflows/{workflow_Uuid}`. Click `Try It Out`<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/e88f6ceb-b74e-46eb-bd3e-34c0ce6c28f0" width="600"> 
2. In the `workflow_Uuid` box, enter the UUID of the webhook you created in the previous section.<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/c47fae94-c77f-44b3-941b-dab58d642c81" width="400">
3. Now we need the UUID of a Turbonomic action to test the webhook. One way to do this is to use your web browser's Developer Tools and open the Action Center in Turbonomic. This will allow you see the Action API call response which contains UUIDs for Turbonomic's pending actions. 
   1. In a new browser tab, navigate to the Turbonomic web interface.
   2. While on this page, open your web browser's `Developer Tools` > Navigate to the `Network` section
   3. In the Turbonomic interface, navigate to any window that shows the `Pending Actions` widget. Click the widget's `Show All` button.<br>
      <img src="https://github.com/turbonomic/orchestration/assets/30292381/635751ab-67de-4db5-a971-39477bbc9283" width="600">
   4. In the `Developer Tools > Network` window, notice an `actions` API call is made. Click on it and open its `Preview` tab.
   5. You'll see a list of actions - the same actions that are visible in the Turbonomic interface. Expand one of the actions. Record its `actionID`.<br>
      <img src="https://github.com/turbonomic/orchestration/assets/30292381/47a8e6e1-c7c4-4aa5-960a-8650daaff668" width="900">
4. Back on the Swagger page, in the `body` section, replace <YOUR_ACTION_ID> with the `actionID` you recorded above. Click Execute.
   ```
   {
     "operation": "TEST",
     "actionId": <YOUR_ACTION_ID>
   }
   ```
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/05d585f5-8a60-4984-8e62-b67c363441f8" width="475">
5. Scroll down to the `Response Body` section and verify you received the following response:
   ```
   {
     "succeeded": true,
     "details": "The call to webhook endpoint was successful."
   }
   ```
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/230f6519-c75a-46cc-87af-c61b5427b904" width="475">
6. Your webhook has been successfully triggered! If you were using the [webhook.site](https://webhook.site/) webhook as an example, you can see Turbonomic successfully sent the action payload and it was received. You can now see all the action details that can be referenced in your custom webhook integration.<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/f9b2feb7-4373-4d1e-87d8-1d77f83871dd" width="700">

## 4. Attaching a Webhook to a Policy
Now that you've created a webhook and verified it executes properly, create an Automation Policy and attach your webhook to it.
1. In the Turbonomic web interface, go to `Settings` > `Policies`<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/8bf3051f-7c83-4d1d-bceb-c2c51a555a9f" width="400">
2. Click on `New Policy`<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/86231429-976d-45c6-a4b4-b6966d4f0236" width="600">
3. Select `Automation Policy`<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/5b5ef094-4b7d-4d92-b330-171c6cdb1d9d" width="400">
4. In this example, we'll select `Virtual Machine`. You can integrate a webhook into any automation policy for any entity type.<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/61e2d1f2-5811-45c0-b6dc-cbd5f4c544a3" width="300">
5. Provide a name for your policy. Example: `VM Resize with Webhook`<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/5cc9dbef-1f37-4a6e-ba99-02d7ca85e819" width="600">
6. In the `Scope` section, click on `Select Group of Virtual Machines` to specify which VMs should have this policy applied to them.<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/756c6302-5b9f-4d0c-a5e7-1857dcb4c70d" width="600">
7. Select an existing Group or click `New Group` to create something new. Click `Select` when done.<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/7a1e0fbd-fcf2-40c2-a0fb-46f935a28dae" width="600">
8. Once you've selected your Scope, expand `Automation and Orchestration` and click on `Add Action`<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/7d3a3b0c-7128-4e78-9c48-7734e680fa0a" width="400">
9. In action type select the actions you'd like to associate with your webhook. In this example, we'll select `VCPU-Resize-Up`, `VCPU-Resize-Down`, `VMEM-RESIZE-UP`, `VMEM-RESIZE-DOWN`<br>
   <img src="https://github.com/turbonomic/orchestration/assets/30292381/224d5f07-1a57-49c5-8cf6-e090d4f5b1b1" width="600">
10. We'll leave the `Action Acceptance` set to `Manual`. In this example, we'll tell our webhook to trigger `After Execution` of an action. Expand the drop down for `After Execution` and select `Notify action workflow`.<br>
    <img src="https://github.com/turbonomic/orchestration/assets/30292381/9f39ac9d-ab1e-4bbf-bf91-1e0e56e94c0e" width="600">
11. Click `Select Workflow`<br>
    <img src="https://github.com/turbonomic/orchestration/assets/30292381/3ae26675-bd38-4a8e-8c1f-b66be8aa18aa" width="600">
12. You'll see the list of workflows (ie Webhooks) that you've created. In this example, we'll select the webhook we created in the previous section. Click the check box of the workflow and click `Save`.<br>
    <img src="https://github.com/turbonomic/orchestration/assets/30292381/25444519-b24b-4a74-9da6-5d4113e95044" width="600">
13. Click `Submit`<br>
    <img src="https://github.com/turbonomic/orchestration/assets/30292381/953c0fa9-24c7-4ad1-9416-b09d09ad0b90" width="600">
14. Click `Save Policy`<br>
    <img src="https://github.com/turbonomic/orchestration/assets/30292381/b0cb49af-b7a1-4157-8147-573316077ca5" width="600">
15. Once you've saved the policy, you'll need to wait ~10 minutes for Turbonomic to associate the policy with the scope you selected. To verify once it's done, on the navigation side bar, select `Search` > `Groups` > Type the name of the group you used in the Scope of the policy. In my example, that was `My VMs`. Click on the Group to navigate to its `Overview` page.<br>
    <img src="https://github.com/turbonomic/orchestration/assets/30292381/1588c8c2-9773-49f3-8757-c68dc69e1384" width="800">
16. Click on the `Policies` tab at the top to see if the your policy has been associated with the group. If you don't see it listed, wait a few more minutes and refresh the page.<br>
    <img src="https://github.com/turbonomic/orchestration/assets/30292381/16f5a1f8-0111-4819-ae1d-11417d702d52" width="800">
17. Now that it's associated, go to the `Actions` tab. Since the Policy we created is for `Virtual Machine` `VCPU` and `VMEM` resize actions, let's navigate in Action Center to `Resize` > `Virtual Machines`<br>
    <img src="https://github.com/turbonomic/orchestration/assets/30292381/9d244470-8ba7-4740-bd06-f4de124b8360" width="1000">
18. To confirm the webhook will be triggered when we take an action, let's....take an action! Check the checkbox of one of the actions and click `Execute`.<br>
    <img src="https://github.com/turbonomic/orchestration/assets/30292381/142b4a67-2da7-483c-bb63-9b1ced28bd09" width="1000">
19. Once the action is executed, you can see the webhook was triggered to send the action payload to the [webhook.site](https://webhook.site/) URL. It works! <br>
    <img src="https://github.com/turbonomic/orchestration/assets/30292381/fb1a295b-e5ab-4d2a-8170-e91c7cfd08be" width="800">
20. Now you can reference the real-world [examples](https://github.com/turbonomic/orchestration/wiki/Webhooks#examples) and start building your own webhooks.