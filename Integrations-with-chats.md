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

![selection_007](https://cloud.githubusercontent.com/assets/6038179/6088412/0199cfd0-ae4e-11e4-83af-2fa151af0b3b.png)

That's it. Next time you create or close a review, Revizor will send a notification to a Kato.im chat.

## Hot to connect to Slack.com

**Step 1: set up channel**. Create a new channel or use existing one. Select the item "Add service integration..." from the drop-down menu in the channel's header.

![add integration for Slack](https://cloud.githubusercontent.com/assets/6038179/6097956/7b52ff52-afc7-11e4-9369-216a922f26eb.png)