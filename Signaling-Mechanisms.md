Paco currently supports two ways to signal users: Triggers and Schedules. Otherwise, the user will respond to an experiment directly by self-reporting.

### Triggers
[Triggers](Triggers) are like SMTP trap events. They are interrupts to Paco via Android Broadcast events that allow us to receive events of interest from the Operating system. 

### Schedules
Schedules come in many flavors, but primarily there are two basic types:
* [ESM Scheduling](ESM-Scheduling), or a random, momentary schedule
* [Fixed Time Scheduling](Fixed-Time-Scheduling) a set time of signals.