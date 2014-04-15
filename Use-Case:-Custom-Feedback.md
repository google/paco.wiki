The experiment creator can override the existing feedback rendering shown to users after responding to an experiment. They can use html, javascript, and css to craft a unique response to the user.

In order to help with this feedback, the javascript environment will have access to the experiment's definition and the collected responses of the user. The javascript can use these to create responsive feedback predicated on the user's answers.

**Defining Custom Feedback in an Experiment**

1. Experimenter creates new experiment.
1. Experimenter chooses a type of feedback for the experiment and defines the details:
    1. Static Message: Experimenter is shown a text field with the standard message, "Thanks for participating". Experimenter may modify this message.
    1. Reflective Feedback: This is a built-in html/javascript type that shows the user their last response and provides links to charts for each experiment input to allow the user to explore historical data for that input.
    1. Responsive Feedback: Experimenter is shown a form to define if/then rules for showing messages and responding to the user based on the user's responses.
    1. Custom Code Response: Experimenter is given a javascript/html/css editor in which they can type their own custom web page. The javascript environment includes access to the data for the experiment and the definition of the experiment itself. The javascript environment also provides an api to save data into the datastore for the experiment as well as launch a function to launch the email app.

**Javascript API**

The javascript API available in the custom webview comes from the default.js and custom_base.js files, currently in the Android source directory. 

  

**Rendering Custom Feedback in a Client Application**
Flow:
1. User responds to experiment. 
1. User saves response.
1. User is shown feedback page.
   1. if feedback is default user is shown standard page.
   1. if feedback is custom, user is shown embedded webview with custom feedback definition.