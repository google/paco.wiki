# DRAFT

# Outline of a potential new api endpoint design fdor Paco.

This is an outline of the new design, not currently on the develop branch yet.

# Overview

Paco allows users to create experiments, which they and other users can respond to.
We divide users into two general categories: observers and subjects.
Observers create and administer experiments, while subjects join and respond to experiments.
Optionally, an observer can limit who can view (and hence join) and experiment to a select set of subjects.
We call such a set the *viewers*.


# Model

## Experiments

An experiment is a schedule of when to signal subjects and collection of inputs that subjects can respond to.
It is defined by the following attributes:

<table>
  <tr><td>**title**</td><td>name of the experiment</td></tr>
  <tr><td>**description**</td><td>description of the experiment</td></tr>
  <tr><td>**creator**</td><td>the name of the creator  of the experiment</td></tr>
  <tr><td>**consent form**</td><td>phrase used to inform subjects about the experiment</td></tr>
  <tr><td>**published**</td><td>whether the experiment is published or not</td></tr>
  <tr><td>**signal-schedule**</td><td>schedule for signaling subjects</td></tr>
  <tr><td>**inputs**</td><td>ordered list of inputs that subjects respond to</td></tr>
  <tr><td>**observers**</td><td>list of users that observe the experiment</td></tr>
  <tr><td>**viewers**</td><td>list of users that can join the experiment (or none if any user can join)</td></tr>
  <tr><td>**subjects**</td><td>list of users that have joined the experiment</td></tr>
</table>

The server internally maintains some meta-data about experiments including:

<table>
  <tr><td>**id**</td><td>a unique identifier</td></tr>
  <tr><td>**version**</td><td>a strictly increasing number used for optimistic concurrency control</td></tr>
  <tr><td>**deleted**</td><td>whether the experiment has been deleted (i.e. a soft-delete)</td></tr>
</table>

### Signal-Schedule

A signal-schedule is a combination of a schedule (i.e. dates when the experiment should be run) and signal (i.e. specific times when the experiment should be signaled). In additional to the signal and schedule, an observer can specify whether the signal-schedule is editable by the user (e.g., to accommodate their unique work schedule). This customized signal-schedule can be communicated to the server.

### = Schedule =

A schedule defines on what days the experiment should be run. For now, we support daily, monthly and weekly schedules. All schedules have a **start date** and **end date** which is the interval during which the experiment is run.

### == Daily ==

A daily schedule causes the experiment to signal every **N** days from the start date until the end date.

### == Weekly ==

A weekly schedule causes the experiment to signal every **N** weeks on a chosen set of days of the week from the start date until the end date.

### == Monthly ==

A monthly schedule causes the experiment to signal every **N** months on either a) specific day of the month (e.g., the 4th) or b) on a particular week and day of that week (e.g., the 2nd monday) from the start date until the end date.

### = Signal =

A signal defines how often within the schedule the user should be signaled. We support fixed and random signals.

### == Fixed ==

A fixed signal asks the user to provide a **N** responses at predetermined times (e.g., at 9am, 12pm, and 5pm, for **N=3**).

### == Random ==

A random signal asks the user to provide **N** responses chosen randomly between a **start time** and **end time**.

### Inputs

An input describes what the experiment actually is. All inputs have the following attributes:

<table>
  <tr><td>**name**</td><td>a short name of the input</td></tr>
  <tr><td>**required**</td><td>whether the input requires a response</td></tr>
  <tr><td>**conditional expression**</td><td>an expression that determines whether the input should be displayed</td></tr>
</table>

There are many types of inputs one can imagine, we describe a few below.

### = Text =

A text input shows the user a **question** and allows them to input an answer that is optionally **multiline**.

### = List =

A list input shows the user a **question** and allows the user to select from a list of **choices**, possibly with **multiselect**.

### = Likert =

A likert input shows the user a **question** and lets the user choose from a likert scale with customized **labels** or **smileys**.

### = Location =

A location input simply records the user's location without prompting the user.


## Events

An event is a subject's collection of outputs at some time for a particular experiment.
It is defined by the following attributes:

<table>
  <tr><td>**subject**</td><td>user that is providing the response</td></tr>
  <tr><td>**experiment**</td><td>experiment the user is providing a response to</td></tr>
  <tr><td>**signal time**</td><td>the date and time when the response was signaled</td></tr>
  <tr><td>**response time**</td><td>the date and time when the subject gave the response</td></tr>
  <tr><td>**outputs**</td><td>a map of outputs corresponding to the experiment's inputs</td></tr>
</table>

### Outputs

An output is a key-value pair where the key corresponds to the name of the input and the value corresponds to the subject's response for the associated input.

----

# = API

We expose a RESTful HTTP API that clients can use to discover, create, and join Paco experiments.
All entities are encoded as JSON.

## Experiments

<table>
  <tr><td>`POST /observer/experiments`</td><td>create an experiment</td></tr>
  <tr><td>`GET /observer/experiments`</td><td>list (briefly) the experiments the user can observe</td></tr>
  <tr><td>`GET /observer/experiments/{id}`</td><td>retrieve the full experiment if the user can observe it</td></tr>
  <tr><td>`PUT  /observer/experiments/{id}`</td><td>edit an experiment the user observes</td></tr>
  <tr><td>`DELETE /observer/experiments/{id}`</td><td>delete an experiment the user observes</td></tr>
  <tr><td>`GET /experiments`</td><td>list (briefly) the experiments the user can join</td></tr>
  <tr><td>`POST /experiments/{id}`</td><td>join an experiment if the user can</td></tr>
  <tr><td>`GET /experiments/{id}`</td><td>retrieve the full experiment if the user can view it</td></tr>
  <tr><td>`GET /subject/experiments`</td><td>list of experiments the user has joined</td></tr>
  <tr><td>`DELETE /subject/experiments/{id}`</td><td>leave an experiment the user has joined</td></tr>
</table>

## Events
