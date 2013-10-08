### Every system has an architecture. This is Paco's.

# Introduction

Paco is designed to be as simple as possible without being simplistic. We keep iterating the design based on findings from each study. So far, Paco has been used for over 500 studies and we are still learning. 

# Details
### Paco is composed of four main systems

* [Server Architecture](https://github.com/google/paco/wiki/Server-Architecture)
    Right now, an AppEngine Java Server using backends and other services for processing data. 
* [Web Client Architecture](https://github.com/google/paco/wiki/Web-Client-Architecture)
    A web client, made with GWT and JDO (currently). Used for designing experiments as well as responding to experiments and doing experiment management.
* [Android Client Architecture](https://github.com/google/paco/wiki/Android-Client-Architecture)
    An Android 2.2+ app where participants manage and respond to 
* [iOS Client Architecture](https://github.com/google/paco/wiki/iOS-Client-Architecture)
    An iOS 7 app where participants manage and respond to experiments.

Each of the clients operates according to the:
* [Client Server Communication](https://github.com/google/paco/wiki/Client-Server-Communication)
    The server endpoints and data transfer between client and server.

### Other System Components & Utilities
Some other parts we think are useful are utilities for mashing up the data coming out of the server or the phone. More on that later.
* [Commandline Tools](https://github.com/google/paco/wiki/Command-Line-Tools) (curl) for http retrieval and posting
* [Small Paco Event Query Language](https://github.com/google/paco/wiki/Small-Paco-Event-Query-Language) for narrowing searches for events when using http directly
* [Sample Java Http Client](https://github.com/google/paco/wiki/Sample-Java-Http-Client) using ClientLogin auth