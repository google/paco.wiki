# Every system has an architecture. This is Paco's.

# Introduction

Paco is supposed to be simple. I am still not sure the idea is right, or the design is right. Also, it is a prototype. You have been warned. That said - it works for lots of useful purposes (no warranties though).

# Details

There are two obvious parts:
- [[Server Architecture|Server]] - Right now, an AppEngine Java Server using GWT and JDO (currently) where experiments and data are kept
- [[Client Architecture|Client App]] - Right now, an Android 2.2+ app where experiments are run and data is kept
And then the third obvious part:
- ClientServerCommunication - How they talk to each other
  
Some other parts we think are useful are utilities for mashing up the data coming out of the server or the phone. More on that later.
- CommandLineTools (curl) for http retrieval and posting
- SmallPacoEventQueryLanguage for narrowing searches for events when using http directly
- SampleJavaHttpClient using ClientLogin auth