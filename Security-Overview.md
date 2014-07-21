# How Paco Handles Data
Paco is hosted on AppEngine and server-side data is stored in the AppEngine datastore. Client-side data is initially collected on the mobile device if a user is participating on iOS or Android. The data is stored behind authentication and authorization mechanisms on all platforms using the respective services of those platforms. 

**Authentication**
Paco uses Google as an authentication provider. All Application traffic is served over secure sockets and is authenticated and authorized by use of a Google account, e.g., Gmail, or Google Apps account. 

**Authorization**
The data is authorized to be seen by experimenters and participants in experiments. In the case of N=1 studies, those are one and the same person. 

**Experiment Visibility**
An Experimenter can always see the experiments they have created. 

A Participant can see experiments that they have created, that have been published directly to them, and that have been published publicly for all to see and join.

**Data Visibility**
An Experimenter can see all the data collected for their own experiments.

A participant can only see their own data in any experiment in which they participate.

**Administrative Access for System Maintenance**
The administrators of the Paco service as a rule will not see Experiment information or Experiment data unless it is absolutely necessary in the process of debugging or fixing the service. We believe your data is yours. We do count the number of experiments created and the amount of data passing through our system for the purpose of delivering and improving the service but we do not see the contents of that information.