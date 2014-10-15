# Overview
The first goal of the website redesign is to make it easier for people to find out about Paco and get Paco installed and keep up to date with Paco news and tutorials on our blog.

The second major goal of the web app redesign is to make it easier to create experiments and to manage ongoing experiments. 

Lastly, we want to make it easier for participants to respond to web-based studies.

# Landing Page Redesign Details
The first goal is mostly informational and we have already made good progress on that design. It will contain links to the app stores, a link to login to the webapp, an about section with an intro video, a link to the blog and a link to getting involved with development, and contact info (email & mailing list for users).

# Web App Redesign Details
In general, the menu based organization is maybe not the best design because we don't have that many menu items and we probably need to get rid of some that we currently have.

Another problem is the split between Joined Experiments and Administered Experiments. There is not that much difference between the two views of experiments and it may be more confusing than useful. Perhaps instead it is better to manage the difference on one view when the user is an admin instead of or as well as a participant.

Most importantly, the creation of experiments is challenging for users because of the number of options for creating Paco Experiment designs. We should make it easy to create simple experiments and possible to create complex experiments with minimal technical support.

## Easier Experiment Creation
### Contextual help items
When a user is creating an experiment, it would be better to have a way to get help about each individual piece of configuration near that element on the screen instead of having to go to a separate help document. 

### Cleaner organization of the experiment definition form
Right now, the form scrolls quite a bit and has many sections. There will be more sections in the future. If we can organize it better it might help researchers create experiments more easily and quickly. Basically, it has most of the elements in the order researchers want but there are a lot of elements and not all of them are mandatory and not all of them are in the correct order. See below for more specific use cases.

### Allow reordering of questions
Make it possible for researchers to move questions up and down as well as adding and deleting questions so that they can easily edit the questions and ordering iteratively.

### Allow creation of Signal Groups (need a better name)
A signal group is a combination of, <Set of Questions, Signaling Mechanisms, Duration (Fixed length or OnGoing>. Currently, creators can specify one set of Questions and one Signaling Mechanism and the duration of the whole experiment (either an ongoing experiment or a fixed duration with a start and end date). Creators would like to be able to specify multiple groups.

For instance, a creator might ask one set of questions only at the beginning of the study, such as a pre-questionnaire. Then they might have a set of questions which are asked randomly as the main part of the study. This would be two signaling groups, each containing a set of questions, signaling mechanisms, and a duration. In this case the pre-questionnaire duration would be a new type (beginning of experiment). There should also be an option for an end-of-experiment Signaling Group duration which would be for post-questionnaires and would be the day after the end date.

Another example, is that the creator might want to ask some questions when the user hangs up the phone and other questions at the end of each day of the study. This would be two Signal Groups. The first has a set of questions and a Signaling Mechanism that is a Trigger for Phone hangup. The second Signal Group has a Signaling Mechanism that is a daily schedule with a time at the end of the day and a set of questions to ask at that time. 

### Allow specification of multiple triggers for a Signal Group
Right now only one Trigger can be specified for a set of questions. For example, the Trigger could be when the user Hangs up the Phone or becomes present. The Creator should be able to specify that either event can be the trigger. Essentially this is specifying a list instead of just one item

### Allow specification of a probability that a trigger event will cause a Signal to the user
Right now, when the Signaling Mechanism is a Trigger, we can only control when and how often a user gets signaled with two parameters. We can set a delay from when the Trigger event occurs before we will Signal the user and we can set a minimum buffer between Signals to prevent excessive Signaling. The creator should be also able to specify a probability that we will signal as well. When the Trigger event happens, Paco will roll a die and if the probability is higher than the specified probability value, it will Signal the user. Otherwise, it will not. 

### Allow bookmarkable pages in the webapp 
This is so that researchers can jump to an experiment definition, or a monitoring page, and so that participants can jump to a form to fill out an experiment in the webapp.
Right now it is a webapp in a page with no bookmarkable pages. 

### Don't load all experiments on entry to the web app or have an archive function 
This list of joined or administered experiments can get long for prolific researchers and participants. We shouldn't try to load everything immediately.
Maybe also, we should have a way for researchers to archive experiments so that they are not always visible.

### Allow specification of a rolling duration
Right now, a creator can specify that an experiment's duration is ongoing (for perpetuity) or a fixed duration starting on a date and ending on a later date. There should be a new option to specify that an experiment will run for two weeks from the join date. This allows for opportunistic signups with a bounded duration.

### Create optional setting to randomize order of questions
There should be a setting, per set of questions, that allows the creator to specify that the questions will be randomized when shown to the user to respond.

### Create optional setting to randomize order of list choices in a question
There should be a setting on a List choice type question that allows the creator to specify that the choices will be randomized when the question is shown to the user to respond.

## Easier Experiment Participation Monitoring
### View Data with a drill-down by participant
Right now, the View Data command in the web app shows either one user's data (Joined view) or all users' data (Admin view). We should have an option to drill down to see just the data for one user in the Admin view. 

### Participation Stats by participant for each day of study
Right now on the Stats report, we show the participation rate for Today and for the cumulative days of the experiment. Researchers would like to view the stats for a participant by each day of the study. This might need to be a drill down view to accommodate experiments with an Ongoing Duration.


