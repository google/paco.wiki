## Give programmers a way to create a notification in the system tray to communicate to the user

The first task is to leave a reminder while users are off doing something on the mobile device for the experiment and allow them to get back into the experiment to complete the task they were doing.

### Setting a notification with a paco.createNotification call
A programmer using custom rendering should have an api,

`paco.createNotification("title", "detail", ring=false, buzz=false) `

that they can call to communicate to the user. 
If the user clicks on the notification, it should be dismissed and take the user to the experiment executor form.

### Stopping an Experiment removes any user-created notifications
If the experiment is stopped or expires, the user-created notifications for that experiment should be deleted from the tray.