_You can trigger a user to respond to an experiment by sending Paco a Broadcast Intent on Android._

**This allows inter-app communication for two main uses:**
* Conducting User Experience Research by instrumenting the Android app to be studied
* Building additional functionality as separate apps that can trigger Paco experiments

### How it Works
When the user of your app causes an action which you instrumented to execute, the broadcast call to Paco will execute.</br>
Paco is listening for these Paco Trigger Broadcast events. </br>
If there is an running experiment that is listening for the Source Identifier, Paco will create a Notification for that experiment informing the user to respond.

### Steps to Trigger Paco from Your App
1. Add the following helper function to your system.
<pre><code>
    // @param String sourceIdentifier This uniquely identifies your action and is
    //   specified in your Paco Experiment as the source action.
    private void notifyPaco(String sourceIdentifier) {    
        Intent i = new Intent("com.pacoapp.paco.action.PACO_TRIGGER");
        i.putExtra("sourceIdentifier", sourceIdentifier);
        sendBroadcast(i);
    }
</pre></code>
1. Call the helper at the point where you want to trigger Paco.
<pre><code>
    notifyPaco("myAppEventIDString");
</pre></code>

### Building an Experiment to listen for that Trigger.
1. Go to the [Paco admin screen](http://www.pacoapp.com/)
1. Go to 'Administer Experiments/ Create New Experiment'
1. For 'Choose Signaling Mechanism', select 'Triggered Signaling'
1. For 'Choose Trigger', select 'Paco Trigger'
1. For 'Source of Paco Action', enter the unique string you specified in the broadcast call for your event above