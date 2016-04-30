_How to translate Paco to a new language_

# Introduction

We have recently added the necessary support to translate the Paco Android app into new languages. We are still working on translations for the iOS app and the web app. 

We already have translations for the Android app in Hindi, Bengali, Tamil, Marathi, Kannada, Gujarati, and Greek. If you would like to add a new language for Android please follow these steps and send us your translated files as a [Github Pull request](https://help.github.com/articles/creating-a-pull-request/). If you are not a developer, you can send us the translated file directly and we can submit it for you.

Note: to submit to our codebase, you must sign the [Contributor License Agreement](https://cla.developers.google.com/clas/new?domain=DOMAIN_GOOGLE&kind=KIND_INDIVIDUAL) first.

If you would like to add translation support for iOS or the web app please email us as we would be happy to help you make it happen.

# Android Instructions for Translators

There are a couple of files that are involved in translation. The systems always fall back to English if there is no available translation. 

### Android Strings Files

[strings.xml](https://github.com/google/paco/blob/develop/Paco/res/values/strings.xml) is the main file of strings to be translated. In Android, there is a different [resource folder](https://github.com/google/paco/tree/develop/Paco/res) for each language translation that contains a strings.xml file.

To create a new translation, create a new folder under the [Paco/res](https://github.com/google/paco/tree/develop/Paco/res) directory with the name, values-xx, where xx is the two-letter country code for the language you are translating. Inside create a copy of the strings.xml file with the translations to the new language according to the example below

### Android strings.xml file example translation

Here is how to provide translations. From the default English [strings.xml](https://github.com/google/paco/blob/develop/Paco/res/values/strings.xml) file in the [values folder](https://github.com/google/paco/tree/develop/Paco/res/values):

         <string name="go_to_network_settings" description="Button label">Network Settings</string>

to Hindi, in [values-hi/strings.xml](https://github.com/google/paco/blob/develop/Paco/res/values-hi/strings.xml), becomes

     <string name="go_to_network_settings">नेटवर्क सेटिंग</string>


(Note, the description can be omitted in the translated file)

The part between the tags `<string name="key">` and `</string>` is the translated portion which is looked up by the key, "go_to_network_settings".


### Files that are out of date and should not be translated right now
- [help_fi.html](http://code.google.com/p/paco/source/browse/Paco/assets/help_fi.html?name=develop) - Android 
User's Guide
- [welcome_paco_fi.html](http://code.google.com/p/paco/source/browse/Paco/assets/welcome_paco_fi.html?name=develop) - Android Welcome/About page

### Web app (Server) Strings Files
- AngularJS to be done - [AngularJs doc](https://docs.angularjs.org/guide/i18n)

### iOS strings
TBD

----


I hope this introduction to translation helps. We are happy to work with you on this.


----


### Third Party Framework Localization References

For more information about how to translate strings for Android and for AngularJs (our web app framework), please see the following resources. They describe more complex topics like strings with embedded variable values that are produced programmatically and other formatting concerns.

  *[Android Localization](http://developer.android.com/guide/topics/resources/localization.html)
  *[AngularJS Localization](https://docs.angularjs.org/guide/i18n) 

----


# Details for Programmers

The loading of the html files and other text resources like `eula` and `index2.html` happens outside of the localization framework in Android and the GWT web app. The code currently asks for the locale explicitly to get the language code, e.g. "en" or "fi" and then looks for the corresponding file, e.g., help.html becomes help_fi.html.  This is not a great system and we should rework it into a shared component or find another way to fit into the platform's respective localization frameworks. 

Right now this is implemented as a generic resource lookup class, [LocaleHelper](http://code.google.com/p/paco/source/browse/Shared/src/com/google/paco/shared/client/LocaleHelper.java?name=develop) that is shared between Android and GWT. There are corresponding subtypes [GWTLocaleHelper](http://code.google.com/p/paco/source/browse/Paco-Server/src/com/google/sampling/experiential/client/GWTLocaleHelper.java?name=develop) and [AndroidLocaleHelper](http://code.google.com/p/paco/source/browse/Paco/src/com/google/android/apps/paco/AndroidLocaleHelper.java?name=develop) that deal with the differences in how each platform gets the language for the locale.


### Android Resource Files

On Android, we have the AndroidLocaleHelper as an abstract, generic class for subtyping to produce the particular type of localized resource you need. It is used in the following places.

- [WelcomeActivity](http://code.google.com/p/paco/source/browse/Paco/src/com/google/android/apps/paco/WelcomeActivity.java?name=develop) - Loads the proper About page html file.
- [HelpActivity](http://code.google.com/p/paco/source/browse/Paco/src/com/google/android/apps/paco/HelpActivity.java?name=develop)- Loads the proper user's guide html file.
- [Eula](http://code.google.com/p/paco/source/browse/Paco/src/com/google/android/apps/paco/Eula.java?name=develop) - Loads the End User License Agreement screen on install with the appropriate text file.

**Note** Be sure to add the utf-8 headers and set the encoding of all files to utf-8.

To set file headers for html 4 and html 5, add meta tags to the head section:
    <meta charset="UTF-8">
    <meta http-equiv="Content-type" content="text/html;charset=UTF-8">