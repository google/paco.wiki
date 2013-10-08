_You can trigger a user to respond to an experiment based by sending Paco a Broadcast Intent on Android._


# Sending Paco an Event from your Android App
By adding a simple broadcast event call, you can trigger Paco.
Then you can create an experiment that listens for your trigger to notify the user.

**This allows inter-app communication for two main uses:**
* Conducting User Experience Research by instrumenting the Android app to be studied
* Building additional functionality as separate apps that triggers Paco experiments

# Steps to Instrument Your App
1. Add the following helper function to your system.
<pre><code>
/**
 @param String sourceIdentifier This unique identifies your action and is
    specified in your Paco Experiment as the source action.
*/
private void notifyPaco(String sourceIdentifier) {    
    // This is the broadcast event that Paco listens for.
    Intent i = new Intent("com.pacoapp.paco.action.PACO_TRIGGER");
    i.putExtra("sourceIdentifier", sourceIdentifier);
    // This tells android to send out this event
    sendBroadcast(i);
  }
</pre></code>
1. Call the helper at the point where you want to trigger Paco
<pre><code>
    notifyPaco("myAppEventIDString");
</pre></code>

# Building an Experiment to listen for that Trigger.
1. Go to the [Paco admin screen](http://www.pacoapp.com/)
1. Go to 'Administer Experiments/ Create New Experiment'
1. For 'Choose Signaling Mechanism', select 'Triggered Signaling'
1. For 'Choose Trigger', select 'Paco Trigger'
1. For 'Source of Paco Action', enter the unique string you specified in the broadcast call for your event above

# How it Works
When the user of your app causes the action you instrumented, the broadcast call to Paco will execute.
Paco is listening for Paco Trigger Broadcast events. If there is an experiment that is listening for the Source Identifier, then Paco will create a Notification for that experiment informing the user to respond to the experiment.