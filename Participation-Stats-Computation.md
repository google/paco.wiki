# Overview
As Paco has offered the ability to collect ever larger amounts of data, particularly through the app usage logging, our existing system for computing participant stats has become too slow, or, in really large cases, completely non-performant.

This document lays out our new design which is scaling nicely in production.

## Queries that need to be supported
1. Total participation stats for an experiment
1. Total participation stats for a participant
1. Participation stats for each participant on a given date
1. Participation stats for a participant, by day

Each of the queries also need to be filterable by Experiment Group so that individual data collection tasks can be inspected.

These queries are useful to help a researcher understand how a study is going and if any participants are not responding and need to be contacted. Also, this data can guide incentive payout based on participation.

## Attempts that did not work
1. Sharded counters updated online
It was not possible to create sharded counters that could answer all queries without a lot of tedious, prone work.
1. Looping over events table with queries of various sizes
We would either run out of memory or run out of time on large data sets.

## Previous Design
The previous design used an AppEngine's backend module to compute the work in a background thread by iterating over the Event rows to compute stats. This was OK for small-medium data sets but not acceptable for large data sets and for more refined participation statistics,e.g., individual participant stats by date. The individual participant stats were actually not computable due to the limits on range queries in AppEngine. 


# Eventual Solution - Online stats calculation and back-calculation of stats for existing events.

Our solution was to keep a running partial-stats entity, response_stats, that updates stats on a given individual, in a given experiment, for a given survey, on a given date. This allows us to easily answer all 6 queries with a quick scan of the table possibly with a reduction step that groups events into days or overall totals.

![Participant Class Model](https://github.com/google/paco/blob/develop/wiki/ParticipantStatsObjectModel.png)

[Click for larger version](https://raw.githubusercontent.com/google/paco/develop/wiki/ParticipantStatsObjectModel.png)

Above is a diagram of the new classes involved in the statistics.

The `ResponseStat` represents the accumulated statistics for `scheduledResponses`, `missedResponses` and `selfReportResponses` for a particular person `(who)`, on a particular `Date`, for a particular `ExperimentGroup` in a particular `Experiment`.

The `ParticipationStatsService` is the frontend for the entity store for the response stats. It sends queries and updates to the `ExperimentWhoDateResponseStatEntityManager` which talks directly to the data store. For some queries, the `ParticipationStatsService` uses the `ResponseStatSummarizer` to produce aggregate `ResponseStat` objects, e.g., Total Experiment stats.

Below is a diagram of how they are used in the system to update statistics when events are posted and queried when stats are requested.

![](https://github.com/google/paco/blob/develop/wiki/responseStatsUsage.png)

[Click for larger version](https://raw.githubusercontent.com/google/paco/develop/wiki/responseStatsUsage.png)

Whenever a client posts a new `Event` (set of responses) through the `EventServlet`, the `EventRetriever` object persists to the data store and updates the `ResponseStats` through the `ParticipationStatsService`.

Correspondingly, when the `ParticipationStatsServlet` gets a request, it forwards it the `ParticipationStatsService` to fulfill that request with one or more `ResponseStat` objects.

### New, local-time storage and querying
Another problem that we had to solve was the fact that Appengine only stores data in UTC time. This is a problem we have solved before by also storing the timezone so that we could reconstruct a timezone-appropriate object when retrieving events. For participation stats we had another problem now that we are running experiments all over the world, querying to see response rates relative to the participant's timezone. For example, their Saturday might be our Friday if they are ahead of the international date line. We need to monitor their responses tomorrow, today. When querying we don't want to compute stats relative to days in our timezone but rather theirs. 

The calculation was not really feasible using a stored utc time and a separate stored timezone id. So, for the participant stats, all times for dates are stored in local time with a utc offset. Therefore, any query of a given date will query that date against the local timezone of the participant not the observer issuing the report. This solved the problem even though technically it is storing dates in the wrong timezone.

# Back calculation for existing events

Additionally, we had to compute the statistics for the existing 2.2M rows. We tried several different methods but everything was either memory or time prohibitive.

## Failed attempts to compute stats for existing events
1. Bulk data download, processing and bulk upload
This was going to take on the order of 5 days at the rate of download of the bulk data tool
1. Looping in a backend module, background thread
This was too memory prohibitive given that all events had to be held in data store.
1. Looping in parallel task queues, sharding over data for events
This failed because events in multiple parallel queue jobs would need to update the same computed stat row but with eventual consistency it created a race condition.

## Solution using mapreduce library
The ultimate method we chose to was to incorporate the external mapreduce+pipeline libraries that work over the task queues. This allowed us to build a sharded event table query to produce the keys for each stat tuple {experimentId, experimentGroup, date, who} and then reduce that into an individual stat in one reducer which then emitted rows to the response_stats table. This worked well and ran in under 8 minutes.

![Map Reduce Job diagram](https://raw.githubusercontent.com/google/paco/develop/wiki/EventStatMR.png)