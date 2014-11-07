(sub page of [Web site Redesign Use Cases](https://github.com/google/paco/wiki/Web-Site-Redesign-Use-Cases) )
## Easier Experiment Creation
### Cleaner organization of the experiment definition form
Right now, the form scrolls quite a bit and has many sections. There will be more sections in the future (see Signal Groups case). If we can organize it better it might help researchers create experiments more easily and quickly. Basically, it has most of the elements in the order researchers want but there are a lot of elements and not all of them are mandatory.

### Cleaner Navigation from list of Experiments (Administered or Joined) to Editing an Experiment
Right now, we hide the list of experiments when the user chooses "Create New Experiment", but, we leave the list on the side when they Edit an existing Experiment. The move from viewing a list of experiments to editing an experiment needs to make more sense and be cleaner. This includes the navigation when the user saves/updates an experiment or wants to cancel creation or editing of an experiment.

### Allow creation of Signal Groups (need a better name)
A signal group is a combination of, &lt;Set of Questions, Signaling Mechanisms, Duration (Fixed length or OnGoing&gt;. Currently, creators can specify one set of Questions and one Signaling Mechanism and the duration of the whole experiment (either an ongoing experiment or a fixed duration with a start and end date). Creators would like to be able to specify multiple groups.

For instance, a creator might ask one set of questions only at the beginning of the study, such as a pre-questionnaire. Then they might have a set of questions which are asked randomly as the main part of the study. This would be two signaling groups, each containing a set of questions, signaling mechanisms, and a duration. In this case the pre-questionnaire duration would be a new type (beginning of experiment). There should also be an option for an end-of-experiment Signaling Group duration which would be for post-questionnaires and would be the day after the end date.

Another example, is that the creator might want to ask some questions when the user hangs up the phone and other questions at the end of each day of the study. This would be two Signal Groups. The first has a set of questions and a Signaling Mechanism that is a Trigger for Phone hangup. The second Signal Group has a Signaling Mechanism that is a daily schedule with a time at the end of the day and a set of questions to ask at that time. 

### Allow reordering of questions
Make it possible for researchers to move questions up and down as well as adding and deleting questions so that they can easily edit the questions and ordering iteratively.

### Allow specification of multiple triggers for a Signal Group
Right now only one Trigger can be specified for a set of questions. For example, the Trigger could be when the user Hangs up the Phone or becomes present. The Creator should be able to specify that either event can be the trigger. Essentially this is specifying a list instead of just one item

### Allow specification of a probability that a trigger event will cause a Signal to the user
Right now, when the Signaling Mechanism is a Trigger, we can only control when and how often a user gets signaled with two parameters. We can set a delay from when the Trigger event occurs before we will Signal the user and we can set a minimum buffer between Signals to prevent excessive Signaling. The creator should be also able to specify a probability that we will signal as well. When the Trigger event happens, Paco will roll a die and if the probability is higher than the specified probability value, it will Signal the user. Otherwise, it will not. 

### Don't load all experiments on entry to the web app or have an archive function 
This list of joined or administered experiments can get long for prolific researchers and participants. We shouldn't try to load everything immediately but we should have a way to get to them or see the active subset.

### Allow specification of a rolling duration for an experiment
Right now, a creator can specify that an experiment's duration is ongoing (for perpetuity) or a fixed duration starting on a date and ending on a later date. There should be a new option to specify that an experiment will run for two weeks from the join date. This allows for opportunistic signups with a bounded duration.

### Allow specification of "Start" or "End" as the duration of a Question Group for an experiment
Right now, a creator can specify that an experiment's duration is ongoing (for perpetuity) or a fixed duration starting on a date and ending on a later date. There should be a new option to specify that an question group will be asked once at the "Start" of the experiment (upon joining) or at the "End" after the other signal groups durations are over. Alternatively, an experiment creator can just pick a specific start date, ahead of the other question group's start date, for a pre-study group of questions, or similarly, a specific start date after the end date of all other question groups for a post-study group of questions. We only need a relative label like "Start" or "End" to accomodate this behavior with the "Rolling" type duration.

### Create optional setting to randomize display order of Questions in Signal Group
There should be a setting, per set of questions, that allows the creator to specify that the questions will be randomized when shown to the user to respond.

### Create optional setting to randomize display order of the List choices for a List-choice Question
There should be a setting on a List choice type question that allows the creator to specify that the choices will be randomized when the question is shown to the user to respond.

### Archive for Old Experiments
We should have a way for researchers to archive experiments so that they are not always visible. They should be able to go to this archive if they need to reference an old experiment (most likely they are going to copy it and create a new experiment.)

### Contextual help items
When a user is creating an experiment, it would be better to have a way to get help about each individual piece of configuration near that element on the screen instead of having to go to a separate help document. 

### Allow bookmarkable pages in the webapp 
This is so that researchers can jump to an experiment definition, or a monitoring page, and so that participants can jump to a form to fill out an experiment in the webapp.
Right now it is a webapp in a page with no bookmarkable pages. 

### Accommodate large participant groups in the "Publishing" list
How to deal with adding hundreds of participants to the published list. The most common size will  probably be 20-100, but, 800-1000 will not be uncommon and conceivably there could be many more.

### Custom Feedback Editing and Custom Rendering Editing Areas
If the experimenter wants to have custom feedback we use the Ace.js embedded IDE to allow them to edit Javascript that would produce a different feedback page. This needs to fit in the experiment design screens but may have a lot of volume so should be collapsible. When editing is happening it should be big enough to edit 100 column program code and be resizable.

### Publishing Organization Definition
It should be possible to specify an independent organization name and contact email for an experiment so as to protect the creator's email address, identify the source of the experiment, and to facilitate communication between participants and the researcher.

At some point, we will have to validate that experiment creators are truly the organization they say the are, but for now the fact that they are authenticated with a Google account will go a long way towards the honor system.

### Option to Hide Data from Participant until experiment is over
Researchers would like to prevent the user from seeing their data on the phone or the website while the experiment is running. This doesn't necessarily make sense for all experiments, e.g., Quantified Self. So, it should be an option at the experiment definition top-level to hdie the data. By default it should be unset.

### Paragraph Question Type
Researchers would like a larger text area for capturing longer responses. This is simply a set of configuration options on an opentext item. The opentext item can optionally be shown as single line or multi-line. There should also be an option to set the maximum length accepted, e.g., 100 chars, 500 chars, or whatever.