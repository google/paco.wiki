### Overview of the Paco Server

# Introduction

Here is a high-level description of the Paco server.
- It is a servlet and gwt servlet-based system, currently hosted on AppEngine Java.
- It uses JDO as the interface to the AppEngine datastore. That is becoming a problem.
- We use GWT as the client (browser) language.
- There is a layer of DTOs for sending data from the server to the GWT client over GWT-RPC. This is pretty annoying.
- The Android client speaks to the http interface to GET and PUT with JSON payloads.
- We use AppEngine's UserService to handle authentication.
 

# Details
