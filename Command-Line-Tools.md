### Description of talking to Paco server using Curl

# Introduction

You can both retrieve and post events to a PacoServer via http.
You can also retrieve experiments from a PacoServer via http.

# Details

_These examples use [curl](http://curl.haxx.se/)._

First you need to establish an auth cookie to Appengine via Google's clientlogin (note this is also all deprecated, but the new solution (Oauth2) doesn't work yet for native clients).

There is a script checked into tools/scripts that helps you do this.
<pre><code>
    #!/bin/sh
    
    echo "enter email"
    read email
    
    echo "enter password"
    stty_orig=`stty -g`
    stty -echo
    read secret
    stty $stty_orig
    
    export GDATA_AUTH=`curl 2>/dev/null https://www.google.com/accounts/ClientLogin \
      -d Email=$email -d Passwd=$secret -d accountType=HOSTED_OR_GOOGLE -d source=curlExample \
      -d service=ah | grep '^Auth=' | cut -c 6-`
    echo $GDATA_AUTH
</pre></code>
<pre><code>    
    curl -c ~/.paco_cookie "http://<yourAppIdHere>.appspot.com/_ah/login?auth=$GDATA_AUTH"
    
    chmod 600 ~/.paco_cookie
</pre></code>
Make the script executable, chmod 700, then run it,
<pre><code>
    $ ./set_paco_cookie.sh
    
    enter email
    >you@example.com
    enter password
    >
    =>
    <CRAZY LONG AUTH COOKIE>
    <HTML><HEAD><meta http-equiv="content-type" content="text/html;charset=utf-8">
    <TITLE>302 Moved</TITLE></HEAD><BODY>
    <H1>302 Moved</H1>
    The document has moved
    <A HREF="http://www.google.com/gen_204?reason=EmptyURL">here</A>.
    </BODY></HTML>
</pre></code>

That should set up a private cookie store for curl with your auth credentials. Now you can get and retrieve event data from Paco -- until your cookie expires, then re-run this script.


### Retrieving Events

There is also a script checked into tools/scripts for this as well.
<pre><code>
    #/bin/sh
    
    curl -b ~/.paco_cookie "http://<yourAppIdHere>.appspot.com/$*"
    
</pre></code>
<pre><code>
    ./getpaco.sh q='experimentId=<Your Experiment ID>'&json
</pre></code>

Will return all the events for a given experiment that you are allowed to see in json form (because of the &json param).


### Posting Events

There is a script in tools/script to do this.
<pre><code>
    #/bin/sh
    
    curl -b ~/.paco_cookie -d '[{ "who" : "<yourid>@gmail.com", "when" : "20100225:08:38:59+0000", \
    "responseTime" : "20100225:08:38:59+0000", "scheduledTime" : "20100225:08:38:59+0000", \
    "appId" : "android_paco", "pacoVersion" : "1", "experimentId" : "1", \
    "responses" : [{ "name" : "q1", "answer" : "hi", "inputId" : "4"}] }]' \ 
    http://<yourappid>.appspot.com/events
</pre></code>

This says to use the cookie store, created by set_paco_cookie.sh, to do an HTTP POST of a Paco event. A Paco event has some basic properties, like who, when, responseTime, scheduledTime (probably null in this scenario), and then a tuple of key value pairs, called "responses" which contain the responses to the inputs of the experiment. 

"inputId" is the database id on the server of the input that this key/value pair is for. It might be easier to create an event on the server, export it, and then make new copies.

Note: this is a good way to seed test data into your local dev instance for end-to-end testing.