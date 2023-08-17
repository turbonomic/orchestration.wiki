# Overview
- Tips & Tricks for implementing webhooks
- Repository of webhook examples for a variety of different platforms 

## Official Documentation
Please reference the official documentation to understand how Turbonomic leverages webhooks: 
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

# Examples
These webhook examples have been built and maintained by the Turbonomic field organization. Use of these webhooks is *unsupported*.
- [Slack](https://github.com/turbonomic/orchestration/wiki/Webhook-Examples-Slack)
- [SendGrid](https://github.com/turbonomic/orchestration/wiki/Webhook-SendGrid-Examples)
- [Telegram](https://github.com/turbonomic/orchestration/wiki/Webhook-Examples-Telegram)

# Adding a Webhook
Adding a webhook is done via the Turbonomic API. One can use Turbonomic's Swagger API interface to add the webhook.
1. Navigate to the Swagger interface: `https://<YOUR_TURBO_URL>/swagger` or `https://<YOUR_TURBO_URL>/apidoc`
2. Expand the `Workflows` section and locate `POST /workflows`
3. Click `Try It Out`
4. Paste your webhook payload in the `Body` section. See the [`Examples`](https://github.com/turbonomic/orchestration/wiki/Webhooks#examples) section to use pre-defined webhook payload examples for different platforms.
   - For quick testing you can use [webhook.site](https://webhook.site/) to get a URL endpoint and investigate Turbonomic's action payload (the variables you can reference in your custom webhook).
     
   - Here's an payload example using webhook.site, you can replace <YOUR_WEBHOOKSITE_ID>.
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
             "url": "https://webhook.site/<YOUR_WEBHOOKSITE_ID>",
             "method": "POST",
             "template": "$converter.toJson($action)",
             "authenticationMethod": "NONE",
             "trustSelfSignedCertificates": false,
             "type": "WebhookApiDTO"
         }
     }
     ```
5. Click `Execute` to add the webhook to Turbo.


# Testing a Webhook

# Attaching a Webhook to a Policy