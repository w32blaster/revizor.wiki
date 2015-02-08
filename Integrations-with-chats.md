Revizor supports integration with chats. The list of supported chats at this point is:
  
   * [Kato.im](http://kato.im/)
   * [Slack](https://slack.com/)

Following chapters describe the topic in more details.

## How to connect to Kato.im

**Step 1: set up room** In order to integrate Kato and Revizor, please go to your chat first and create a new room or choose existing one. Click icon on the top-right corner and choose "Managre integrations"

![selection_005](https://cloud.githubusercontent.com/assets/6038179/6088316/f321078a-ae4c-11e4-8e77-81c55fbf5bd3.png)

Then, from the list of available plugins choose the "HTTP POST" and activate it. You will see the URL specific for the selected room. Please, copy it.

![selection_006](https://cloud.githubusercontent.com/assets/6038179/6088373/8f0ca2f8-ae4d-11e4-895e-ad7dbda463b4.png)

**Step 2: create chat in Revizor**. In Revizor navigate to the "Settings">"Chats" and click the button "New chat". Paste copired URL to the field **URL**, specify any meaningful name and click "Create" button. Leave fields "channel", "username" and "passwords" empty. 

![selection_014](https://cloud.githubusercontent.com/assets/6038179/6098029/7929af26-afc9-11e4-83c3-73ed6e65d368.png)


That's it. Next time you create or close a review, Revizor will send a notification to a Kato.im chat.

## How to connect to Slack.com

**Step 1: set up channel**. Create a new channel or use existing one. Select the item "Add service integration..." from the drop-down menu in the channel's header.

![add integration for Slack](https://cloud.githubusercontent.com/assets/6038179/6097956/7b52ff52-afc7-11e4-9369-216a922f26eb.png)

Choose the "Incoming WebHooks" and click the "Add" button. On the next step, please, choose desired channel that you wish to use for notifications. 

![Add Webhook implementation on Slack](https://cloud.githubusercontent.com/assets/6038179/6097981/3fc3f21a-afc8-11e4-9996-8fd07c4c8b6f.png)

Then you will see the **Webhook URL** specific for your account:

![Copy Webhook URL from Slack](https://cloud.githubusercontent.com/assets/6038179/6097984/60f7cd8a-afc8-11e4-9cef-98a8aabb84a6.png)

**Step 2: create chat in Revizor**. In Revizor navigate to the "Settings">"Chats" and click the button "New chat". Paste copired URL to the field **URL**, specify any meaningful name and click "Create" button. Leave fields "username" and "passwords" empty. 

![selection_008](https://cloud.githubusercontent.com/assets/6038179/6097994/9d98d8ce-afc8-11e4-9763-36367f99c0fa.png)

That's it! Next time you will create a review, Revizor will notify Slack about it. Like so:

![Revizor sends notifications to Slack](https://cloud.githubusercontent.com/assets/6038179/6098014/18b1255c-afc9-11e4-842f-c09d3834cb53.png)
