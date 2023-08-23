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