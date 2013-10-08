### Overview of the Android App.

# Introduction

The Android client for Paco is the most complex piece of this system because it was designed to run off-network for as long as necessary and to talk to the network when it came around.

Highlights:
- Java Android app
- Stores data in a content provider. This has gotten quite cumbersome to iterate on - needs automation
- Communicates to the server with http and json
- Allows some visualization of the data
- Allows customized feedback pages based on responses to experiments.
- Schedules the next scheduled event only. Updates the next each time it wakes up to signal the current event
- Eventually should even allow the creation of experiments and thus would run completely offline if the user desired

# Details
