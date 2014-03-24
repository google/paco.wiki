### Paco's goal is to improve individuals' quality of life
By enabling better creation of behavioral science-based tools for researchers and individuals, we hope to aid the progress of behavioral science and the discovery of research-vetted, theoretically-sound tools to help everyone understand and improve their own lives.

**What does that mean more concretely?**

Paco should give researchers and individuals tools to easily build experiments to study behavior and to implement and evaluate behavior change theories.

* It should be easy to create experiments to collect behavior and to offer behavior change protocols. 
* It should be easy to deploy and monitor these experiments.
* It should be easy to pull the data out for analysis. 
* It should be easy to analyze data across multiple experiments.
* It should be easy to share data and experimental designs when appropriate and with permission to facilitate propagation of good experiments, replication of results, and in order to create meta-studies.
* It should be easy to compare behavioral theories and protocols to one another by virtue of a common definition and execution platform.
* It should be easy to create visually exciting and nuanced behavioral experiments with a little programming ability.
* It should allow those who want to participate in studies and those who want to conduct studies to easily find each other.


## Creation of Experiments
Most experiments should require no programming, merely specification of the experimental definition. This definition should include:

**What data to collect**
* first-person experiential data
* sensor data (accelerometry, location, photo, audio, video, barometry, temperature, light, humidity, noise)

**When to collect data**
* time-based signaling, e.g., random, fixed, adaptive
* event-based signaling, e.g., geo-fencing, activity on phone, changes in environment

**How to collect it**
* Active interrogation of user
* Passive sampling of sensors

**What to do with the data**
* Process for later analysis
* Use to compute intervention protocol responses (adaptive or dynamic feedback)
* Share with researchers, share with friends, keep completely private

**Custom Experiment definition**

It is also necessary to break out of the predefined definition mechanisms and provide a more powerful means to define behavioral experiments. To this end, Paco provides the ability to define the collection and feedback parts of experiments as HTML, Javascript and CSS. A web programmer can easily use the Paco api to create new input forms and new output forms.

In the future, the full experimental definition will be adaptable while running. This would include the signaling mechanisms as well as the items being collected and how feedback is displayed to the user.

**More Expressive Signaling Mechanisms**

We are in the midst of refactoring the design of experiment signaling to allow composite or compound schedules and triggers to data collection.

      