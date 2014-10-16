(Subpage of [Web Site Redesign Use Cases](https://github.com/google/paco/wiki/Web-Site-Redesign-Use-Cases) )
## Easier Experiment Participation Monitoring
### View Data with a drill-down by participant
Right now, the View Data command in the web app shows either one user's data (Joined view) or all users' data (Admin view). We should have an option to drill down to see just the data for one user in the Admin view. 

### Participation Stats by participant for each day of study
Right now on the Stats report, we show the participation rate for Today and for the cumulative days of the experiment. Researchers would like to view the stats for a participant by each day of the study. This might need to be a drill down view to accommodate experiments with an Ongoing Duration.
This should also list all published users, even if they have not yet joined or responded yet.
This should also show the joined date/stopped date for the participant (maybe near their name). It might be nice to show the current state (joined/stopped) some way on the user as well (maybe color coded or with an icon).

### Cleanup of the Report Generation Flow
Right now, there is a meta-equiv=refresh page that users get for the status of their reports (View Data, Stats, CSV). This page could be cleaner and flow better.