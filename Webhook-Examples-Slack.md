# Prerequisites
- Create a Slack App and enable Incoming Webhooks: https://api.slack.com/messaging/webhooks
- Emoji: All of the messaging examples contain reference to Slack emoji ⚖️ 🛑 🏃‍♂️. Most are standard, but some might not be so you many see some emoji fail to load. Feel free to remove/edit the emoji references in the webhook DTO. There is reference to a Turbonomic emoji `:turbonomic:` which you can add to your Slack if you'd like.
  - [How to Add Custom Emoji to Slack](https://slack.com/help/articles/206870177-Add-custom-emoji-and-aliases-to-your-workspace)
  - [Turbonomic Emoji PNG](https://github.com/turbonomic/orchestration/blob/main/webhooks/slack/emoji-turbonomic.png)

# Tips & Tricks
To create nicely formatted Slack messages, the following links may be helpful:
- Slack message formatting: https://api.slack.com/reference/surfaces/formatting 
- Slack Block Kit Builder: https://app.slack.com/block-kit-builder/

# Examples
For each example, the following details will be shared:
- Screenshot of example
- Variables used from Turbonomic's Action DTO
- User Variables you must supply
- Link to JSON Workflow DTO to add webhook to your Turbonomic instance
- Link to unescaped JSON for Slack Block Kit Builder in case you want to modify the template to your liking

Each example has been written for a specific Action. Please note the `platform` (On-Prem, Cloud, Container, etc), `entity` (VM, DB, Workload Controller, etc), and `action` (Move, Resize, etc) when implementing the webhooks. Webhooks may fail if implemented on the incorrect platform, entity, or action as certain Action DTO variables only exist for specific types of actions. 

## On-Prem VM Host & Storage Move
This Workflow DTO was written to accommodate `On-Prem` > `VM` > `Host|Storage Move` actions. It could work for other actions as long as the action DTO has the same variables.

![image](https://github.com/turbonomic/orchestration/assets/30292381/68408a81-3d0c-4e81-adc1-14e2cc6f0b45)

- Action DTO Variables
  - `$action.target.className`
  - `$action.actionType`
  - `$action.actionState` (using IF/ELSEIF/ELSE statement to evaluate if action is `SUCCEEDED`, `READY`, `IN_PROGRESS`, `FAILED`)
  - `$action.actionMode`
  - `$action.userName`
  - `$action.updateTime`
  - `$action.target.displayName`
  - `$action.currentEntity.displayName`
  - `$action.newEntity.displayName`
  - `$action.risk.subCategory`
  - `$action.risk.description`
  - `$action.target.uuid`

- User Variables:
  - Add your Slack Webhook URL where it says `<YOUR SLACK WEBHOOK URL>`
  - Add your Turbo URL where it says `<YOUR_TURBO_URL>`

- Workflow DTO: [On-Prem VM Move](https://github.com/turbonomic/orchestration/blob/main/webhooks/slack/slack-onprem-vm-move.json)

- Slack Block Builder JSON: [On-Prem VM Move](https://github.com/turbonomic/orchestration/blob/main/webhooks/slack/block-kit-builder-onprem-vm-move.json)

## On-Prem VM Resize
This Workflow DTO was written to accommodate `On-Prem` > `VM` > `Resize` actions. It could work for other actions as long as the action DTO has the same variables.

<img src="https://github.com/turbonomic/orchestration/assets/30292381/fdc239b8-604a-4348-8fff-6d586cfe2005" width="630">

- Action DTO Variables
  - `$action.target.className`
  - `$action.actionType`
  - `$action.actionState` (using IF/ELSEIF/ELSE statement to evaluate if action is `SUCCEEDED`, `READY`, `IN_PROGRESS`, `FAILED`)
  - `$action.actionMode`
  - `$action.userName`
  - `$action.updateTime`
  - `$action.target.displayName`
  - `$action.details`
  - `$action.risk.subCategory`
  - `$action.risk.reasonCommodities` (then using a #foreach loop, iterate through each commodity, `$resizeRisk`)
  - `$action.target.uuid`

- User Variables:
  - Add your Slack Webhook URL where it says `<YOUR SLACK WEBHOOK URL>`
  - Add your Turbo URL where it says `<YOUR_TURBO_URL>`

- Workflow DTO: [On-Prem VM Resize](https://github.com/turbonomic/orchestration/blob/main/webhooks/slack/slack-onprem-vm-resize.json)

- Slack Block Builder JSON: [On-Prem VM Resize](https://github.com/turbonomic/orchestration/blob/main/webhooks/slack/block-kit-builder-onprem-vm-resize.json)

## On-Prem VM Resize with Tags
This Workflow DTO was written to accommodate `On-Prem` > `VM` > `Resize` actions that have a particular tag. It could work for other actions as long as the action DTO has the same variables.

<img src="https://github.com/turbonomic/orchestration/assets/30292381/6eb24f8a-1991-45a5-8bbf-ac927a5a2045" width="630">

- Action DTO Variables
  - `$action.target.className`
  - `$action.actionType`
  - `$action.actionState` (using IF/ELSEIF/ELSE statement to evaluate if action is `SUCCEEDED`, `READY`, `IN_PROGRESS`, `FAILED`)
  - `$action.actionMode`
  - `$action.userName`
  - `$action.updateTime`
  - `$action.target.displayName`
  - `$action.details`
  - `$action.risk.subCategory`
  - `$action.risk.reasonCommodities` (then using a #foreach loop, iterate through each commodity, `$resizeRisk`)
  - `$action.target.uuid`
  - `$action.target.tags["<YOUR TAG KEY>"][0]`
    - For example, if your tag was “Owner Email”, then the variable to use would be `$action.target.tags["Owner Email"][0]` AND when you add to the template, be sure to also escape the quotes. So the final variable would look like `$action.target.tags[\"Owner Email\"][0]`
    - If your VM is missing the “Owner Email” tag then this webhook will fail to generate.

- User Variables:
  - Add your Slack Webhook URL where it says `<YOUR SLACK WEBHOOK URL>`
  - Add your tag key where it says `<YOUR TAG KEY>`
  - Add your Turbo URL where it says `<YOUR_TURBO_URL>`

- Workflow DTO: [On-Prem VM Resize with Tags](https://github.com/turbonomic/orchestration/blob/main/webhooks/slack/slack-onprem-vm-resize-with-tags.json)

- Slack Block Builder JSON: [On-Prem VM Resize with Tags](https://github.com/turbonomic/orchestration/blob/main/webhooks/slack/block-kit-builder-onprem-vm-resize-with-tags.json)

## On-Prem Host Start & Suspend
This Workflow DTO was written to accommodate `On-Prem` > `Host` > `Start|Suspend` actions. It could work for other actions as long as the action DTO has the same variables.

<img src="https://github.com/turbonomic/orchestration/assets/30292381/2a6265a3-0175-410d-a11a-7ad54d468b7e" width="630">

- Action DTO Variables
  - `$action.target.className`
  - `$action.actionType`  (using IF/ELSE statement to evaluate if action is SUSPEND or not)
  - `$action.actionState` (using IF/ELSEIF/ELSE statement to evaluate if action is SUCCEEDED, READY, IN_PROGRESS, FAILED)
  - `$action.actionMode`
  - `$action.userName`
  - `$!action.updateTime`
  - `$action.target.displayName`
  - `$action.details`
  - `$action.target.connectedEntities[0].displayName`
  - `$action.risk.subCategory`
  - `$action.risk.description`
  - `$action.target.uuid`

- User Variables:
  - Add your Slack Webhook URL where it says `<YOUR SLACK WEBHOOK URL>`
  - Add your Turbo URL where it says `<YOUR_TURBO_URL>`

- Workflow DTO: [On-Prem Host Start & Suspend](https://github.com/turbonomic/orchestration/blob/main/webhooks/slack/slack-onprem-host-start_suspend.json)

- Slack Block Builder JSON: [On-Prem Host Start & Suspend](https://github.com/turbonomic/orchestration/blob/main/webhooks/slack/block-kit-builder-onprem-host-start_suspend.json)

## On-Prem Storage Unattached Files Delete
This Workflow DTO was written to accommodate `On-Prem` > `Storage` > `Delete Unattached Files` actions. It could work for other actions as long as the action DTO has the same variables.

<img src="https://github.com/turbonomic/orchestration/assets/30292381/2049b83d-9d27-4821-93d0-5d7a58f6ad00" width="630">

- Action DTO Variables
  - `$action.target.className`
  - `$action.actionType`  (using IF/ELSE statement to evaluate if action is SUSPEND or not)
  - `$action.actionState` (using IF/ELSEIF/ELSE statement to evaluate if action is SUCCEEDED, READY, IN_PROGRESS, FAILED)
  - `$action.actionMode`
  - `$action.userName`
  - `$!action.updateTime`
  - `$action.target.displayName`
  - `$action.virtualDisks[0].displayName`
  - `$action.details`
  - `$action.risk.subCategory`
  - `$action.risk.description`
  - `$action.target.uuid`

- User Variables:
  - Add your Slack Webhook URL where it says `<YOUR SLACK WEBHOOK URL>`
  - Add your Turbo URL where it says `<YOUR_TURBO_URL>`

- Workflow DTO: [On-Prem Storage Unattached Files Delete](https://github.com/turbonomic/orchestration/blob/main/webhooks/slack/slack-onprem-storage_unattached_files-delete.json)

- Slack Block Builder JSON: [On-Prem Storage Unattached Files Delete](https://github.com/turbonomic/orchestration/blob/main/webhooks/slack/block-kit-builder-onprem-storage_unattached_files-delete.json)

## Container Workload Controller Resize
This Workflow DTO was written to accommodate `Container` > `Workload Controller` > `Resize` actions - including compoundActions when more than one resource is being changed in a single action. It could work for other actions as long as the action DTO has the same variables.

<img src="https://github.com/turbonomic/orchestration/assets/30292381/6cfd81b4-be7c-44c4-811a-7b754eb7f3f0" width="630">

- Action DTO Variables
  - `$action.target.className`
  - `$action.actionType`
  - `$action.actionState` (using IF/ELSEIF/ELSE statement to evaluate if action is SUCCEEDED, READY, IN_PROGRESS, FAILED)
  - `$action.actionMode`
  - `$action.userName`
  - `$action.updateTime`
  - `$action.target.displayName`
  - `$action.target.aspects.containerPlatformContextAspect.namespaceEntity.displayName`
  - `$action.target.aspects.containerPlatformContextAspect.containerClusterEntity.displayName`
  - `$action.details`
  - `$action.risk.description`
  - `$action.risk.subCategory`
  - `$action.compoundActions` (then using a #foreach loop, $containerAction)
    - `$containerAction.target.displayName`
    - `$containerAction.risk.reasonCommodities` (then using a #foreach loop, iterate through each commodity, $resizeRisk)
    - `$containerAction.currentValue`
    - `$containerAction.newValue`
    - `$containerAction.valueUnits`

- User Variables:
  - Add your Slack Webhook URL where it says `<YOUR SLACK WEBHOOK URL>`
  - Add your Turbo URL where it says `<YOUR_TURBO_URL>`

- Workflow DTO: [Container Workload Controller Resize](https://github.com/turbonomic/orchestration/blob/main/webhooks/slack/slack-container-workloadcontroller-resize.json)

- Slack Block Builder JSON: [Container Workload Controller Resize](https://github.com/turbonomic/orchestration/blob/main/webhooks/slack/block-kit-builder-container-workloadcontroller-resize.json)

## Container Pod Move
This Workflow DTO was written to accommodate `Container` > `Pod` > `Move` actions. It could work for other actions as long as the action DTO has the same variables.

<img src="https://github.com/turbonomic/orchestration/assets/30292381/98c5ab8c-a661-4def-b398-0533377067c0" width="630">

- Action DTO Variables
  - `$action.target.className`
  - `$action.actionType`
  - `$action.actionState` (using IF/ELSEIF/ELSE statement to evaluate if action is SUCCEEDED, READY, IN_PROGRESS, FAILED)
  - `$action.actionMode`
  - `$action.userName`
  - `$!action.updateTime`
  - `$action.target.displayName`
  - `$action.currentEntity.displayName`
  - `$action.newEntity.displayName`
  - `$action.target.discoveredBy.displayName`
  - `$action.risk.subCategory`
  - `$action.risk.description`
  - `$action.target.uuid`

- User Variables:
  - Add your Slack Webhook URL where it says `<YOUR SLACK WEBHOOK URL>`
  - Add your Turbo URL where it says `<YOUR_TURBO_URL>`

- Workflow DTO: [Container Pod Move](https://github.com/turbonomic/orchestration/blob/main/webhooks/slack/slack-container-pod-move.json)

- Slack Block Builder JSON: [Container Pod Move](https://github.com/turbonomic/orchestration/blob/main/webhooks/slack/block-kit-builder-container-pod-move.json)

## Container VM Provision & Suspend
This Workflow DTO was written to accommodate `Container` > `VM/Node` > `Provision|Suspend` actions. It could work for other actions as long as the action DTO has the same variables.

<img src="https://github.com/turbonomic/orchestration/assets/30292381/237f1b1b-f1e6-4841-9d5e-b9a9ce9b0847" width="630">

- Action DTO Variables
  - `$action.target.className`
  - `$action.actionType`  (using IF/ELSE statement to evaluate if action is SUSPEND or not)
  - `$action.actionState` (using IF/ELSEIF/ELSE statement to evaluate if action is SUCCEEDED, READY, IN_PROGRESS, FAILED)
  - `$action.actionMode`
  - `$action.userName`
  - `$!action.updateTime`
  - `$action.target.displayName`
  - `$action.details`
  - `$action.target.aspects.containerPlatformContextAspect.containerPlatformCluster`
  - `$action.risk.subCategory`
  - `$action.risk.description`
  - `$action.target.uuid`

- User Variables:
  - Add your Slack Webhook URL where it says `<YOUR SLACK WEBHOOK URL>`
  - Add your Turbo URL where it says `<YOUR_TURBO_URL>`

- Workflow DTO: [Container VM Provision & Suspend](https://github.com/turbonomic/orchestration/blob/main/webhooks/slack/slack-container-vm-provision_suspend.json)

- Slack Block Builder JSON: [Container VM Provision & Suspend](https://github.com/turbonomic/orchestration/blob/main/webhooks/slack/block-kit-builder-conatiner-vm-provision_suspend.json)

## Cloud VM & Volume Scale
This Workflow DTO was written to accommodate `Cloud` > `VM|Volume` > `Scale` actions. It could work for other actions as long as the action DTO has the same variables.

<img src="https://github.com/turbonomic/orchestration/assets/30292381/7282ffc2-7820-4a1a-af4b-f0a2e0eb1a49" width="630">

- Action DTO Variables
  - `$action.target.className`
  - `$action.actionType`
  - `$action.actionState` (using IF/ELSEIF/ELSE statement to evaluate if action is SUCCEEDED, READY, IN_PROGRESS, FAILED)
  - `$action.actionMode`
  - `$action.userName`
  - `$action.updateTime`
  - `$action.target.displayName`
  - `$action.details`
  - `$action.risk.subCategory`
  - `$action.risk.description`
  - `$action.currentEntity.discoveredBy.displayName`
  - `$action.currentLocation.displayName`
  - `$action.stats[0].value`
  - `$action.target.uuid`

- User Variables:
  - Add your Slack Webhook URL where it says `<YOUR SLACK WEBHOOK URL>`
  - Add your Turbo URL where it says `<YOUR_TURBO_URL>`

- Workflow DTO: [Cloud VM & Volume Scale](https://github.com/turbonomic/orchestration/blob/main/webhooks/slack/slack-cloud-vm_volume-scale.json)

- Slack Block Builder JSON: [Cloud VM & Volume Scale](https://github.com/turbonomic/orchestration/blob/main/webhooks/slack/block-kit-builder-cloud-vm_volume-scale.json)

## Cloud Volume Delete
This Workflow DTO was written to accommodate `Cloud` > `Volume` > `Delete` actions. It could work for other actions as long as the action DTO has the same variables.

<img src="https://github.com/turbonomic/orchestration/assets/30292381/c2dfb036-03f8-45bb-a3b4-bba270451148" width="630">


- Action DTO Variables
  - `$action.target.className`
  - `$action.actionType`
  - `$action.actionState` (using IF/ELSEIF/ELSE statement to evaluate if action is SUCCEEDED, READY, IN_PROGRESS, FAILED)
  - `$action.actionMode`
  - `$action.userName`
  - `$action.updateTime`
  - `$action.target.displayName`
  - `$action.virtualDisks[0].attachmentState`
  - `$action.virtualDisks[0].tier`
  - `$action.virtualDisks[0].numDaysUnattached`
  - `$action.risk.subCategory`
  - `$action.risk.description`
  - `$action.currentEntity.discoveredBy.displayName`
  - `$action.currentLocation.displayName`
  - `$action.stats[0].value`
  - `$action.target.uuid`

- User Variables:
  - Add your Slack Webhook URL where it says `<YOUR SLACK WEBHOOK URL>`
  - Add your Turbo URL where it says `<YOUR_TURBO_URL>`

- Workflow DTO: [Cloud Volume Delete](https://github.com/turbonomic/orchestration/blob/main/webhooks/slack/slack-cloud-volume-delete.json)

- Slack Block Builder JSON: [Cloud Volume Delete](https://github.com/turbonomic/orchestration/blob/main/webhooks/slack/block-kit-builder-cloud-volume-delete.json)