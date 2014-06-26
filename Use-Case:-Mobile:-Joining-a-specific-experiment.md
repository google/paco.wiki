We want the process for joining an experiment to be both easy and informative. The user should be able to see the details of an experiment and what information it collects in order to decide whether this is an experiment they really want to join.

## Prerequisite Use Cases
Once they have found an experiment, either through the "Find My Experiment" button or through the "Find Public Experiments" button, and have clicked on it to investigate whether they want to join it or not, they should see the following:

### Details of the Experiment
* The title of the experiment
* A description of the experiment
* How long the experiment runs
* The default triggering schedule of the experiment
* The types of data that an experiment collects:
  * Survey responses data
  * Location data at moment of response (preventable)
  * Photo Data at moment of response
  * Phone details: make, model, display size, carrier
  * App Usage and Browser Usage
* Who created it
* An email address to contact the creator

### Informed Consent
If they decide to join, they should be presented with an informed consent screen that includes our legal preamble directing them to pay attention to the experimenter's informed consent statement and to decide if they consent or not. 
**Question**: Should we also show what data the experiment collects on this page instead of on the details page, or, only on the details page, or both pages?

### Schedule Configuration
If they consent, then if the experiment has scheduled signals and the user is allowed to edit them, we present a screen for the user to edit the schedule to be different from the default.

### Canceling
They may back out at any time by using the system back button.

### Completion of Joining
If they save the schedule, or there is no schedule to configure, then the experiment is joined and the user is told that they have succeeded in joining and it should take them to the Running Experiments page.