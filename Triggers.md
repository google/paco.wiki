Triggers are currently only an Android feature. 

All triggers are driven by Broadcast events delivered via the Android Intent system.

The Paco client listens for Broadcast events and if there is a running experiment that is interested, it creates a Notification to the user to respond to that experiment.

Currently, we have implemented three triggers, though we can easily add more as research needs them.

* Phone call hangup - it's what you think it is
* User present - User has opened the phone and unlocked the key guard
* Paco Trigger - a custom broadcast event that Paco listens for and that any app can send. It distinguishes each different callers with a unique sourceIdentifer. If there is an experiment interested in that source identifier, then it creates the Notification. See [Instrumenting Your App](https://github.com/google/paco/wiki/Instrumenting-Your-App-with-Paco-Triggers) for more information.