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

### CSV Export Configuration Interstitial
When generating a CSV export, the user should get an intermediate step that lets them configure some parameters. 
* File name for export, default to experimentname_timestamp.csv
* Checkbox to expand list choices into individual columns in csv output
* Checkbox to anonymize user ids with hashes (replace the Anoncsv output button)
* Option to just generate anonymous_hash<->user_email mapping csv file instead of a data csv file.


### Remove AnonCSV output button and AnonMap buttons
Moved this functionality into the CSV export functions

### Clean up/Redesign the set of command buttons under the experiment
Right now we are accumulating a ton of commands for experiments, at least for administrators. This could be grouped or cleaned up in some way. Really we have reporting/monitoring, exporting, editing, deleting, and hiding. We need to add archiving as well. Purge and Hide need to be clarified. Purge is a hard db delete. Hide just makes it invisible to users so that they can't join it. 
The reason we have these is because a researcher might decide to fully delete the experiment from the datastore. Any user's data will still exist but have no experiment definition to show the question text or experiment title. If the researcher has let it out in the wild and does not want to create this situation, they can just hide it instead.

### Create a way to delete the data for a given user or all users
Need another command that allows a researcher to flush the data for a user in the experiment.
Same for all users. This last might be a purge and delete data function similar to the current purge function. The problematic question is, "when should a researcher be able to delete a user's data?"
