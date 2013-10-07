# How to translate Paco to a new language

# Introduction

We have recently added the necessary support to translate Paco into new languages. 

We have already translated to Japanese and soon we will support Finnish. If you would like to add a new language please follow these steps and send us your translated files.

# Details for Translators

**Note to Translators** - You should be able to read just the details section to learn which files need translating and how to translate them. You can ignore the 'Details for Programmers' section below*

There are several files that are involved in translation. 

They are ordered from the most important to the least important within each part of the system so that you can prioritize your translation efforts. 

The systems always fall back to English if there is no available translation. 

For the purposes of this document, we will assume translation to Finnish in our examples. 

The file names all have a suffix in the name part  that codes to the language code, e.g., index2_fi.html for Finnish or index2_ja.html for Japanese. Note, the one exception is the Android strings.xml file, it is housed in a directory that codes the language, e.g., the Finnish strings.xml is in a folder called, values-fi, and the Japanese is in a folder called values-ja.

### Android Strings Files

- [strings.xml](http://code.google.com/p/paco/source/browse/Paco/res/values-fi/strings.xml?name=develop) - Android key/value pairs of strings used in rendering the app
- [help_fi.html](http://code.google.com/p/paco/source/browse/Paco/assets/help_fi.html?name=develop) - Android User's Guide
- [welcome_paco_fi.html](http://code.google.com/p/paco/source/browse/Paco/assets/welcome_paco_fi.html?name=develop) - Android Welcome/About page
- [eula_fi](http://code.google.com/p/paco/source/browse/Paco/res/raw/eula_fi?name=develop) - The End User license agreement

### Web app (Server) Strings Files

- [MyConstants_fi.properties](http://code.google.com/p/paco/source/browse/Paco-Server/src/com/google/sampling/experiential/client/MyConstants_fi.properties?name=develop) - Static key/value pairs of strings used in rendering the web app
- [MyMessages_fi.properties](http://code.google.com/p/paco/source/browse/Paco-Server/src/com/google/sampling/experiential/client/MyMessages_fi.properties?name=develop) - Dynamic key/value pairs of strings used in rendering the web app. These  are strings that may have programmatic (variable) values inside the translated text
- [index2_fi.html](http://code.google.com/p/paco/source/browse/Paco-Server/src/com/google/sampling/experiential/client/index2_fi.html?name=develop) - The home page on the server when not logged in
- [helptext_fi.html](http://code.google.com/p/paco/source/browse/Paco-Server/src/com/google/sampling/experiential/client/helptext_fi.html?name=develop)  - The web app User's Guide
- [PacoEvetserver.gwt.xml](http://code.google.com/p/paco/source/browse/Paco-Server/src/com/google/sampling/experiential/PacoEventserver.gwt.xml?name=develop) **GWT module config** - Be sure to add the new language mapping into the  file using the GWT notation:
    <extend-property name="locale" values="fi"/>  


### Types of Files

- **Text files** (help_fi.html, welcome_paco_fi.html, eula_fi, index2_fi.html, and helptext_fi.html) can be translated completely.

- **Strings lookup files** These come in two types: properties files (MyConstants_fi.properties, MyMessages_fi.properties) and xml files (strings.xml). String lookup files are set up as key and value pairs where the key stays in English because that is what the programs use to look up the proper language value for a given piece of text in the app.

### String Lookup File Method of Translation

**Property File Example** - In the properties files, one would find the pair: 
       welcomeText=Welcome to Paco 
For Finnish, it would become, 
       welcomeText=Tervetuloa Paco


**XML File Example** -In the strings.xml file, the format is a little different that the properties files. It is what is called xml. Here is how it works:
      <string name='welcome'>Welcome</string>
becomes
     <string name='welcome'>Tervetuloa</string>

The part between the tags `<string name="key">` and `</string>` is the translated portion which is looked up by the key, "welcome".

----


I hope this introduction to translation helps. We are happy to work with you on this.


----


### Third Party Framework Localization Resources

For more information about how to translate strings for Android and for GWT (our web app framework), please see the following resources. They describe more complex topics like strings with embedded variable values that are produced programmatically and other formatting concerns.

  *[Android Localization](http://developer.android.com/guide/topics/resources/localization.html)
  *[GWT Localization](https://developers.google.com/web-toolkit/doc/latest/DevGuideI18n) 

----


# Details for Programmers

The loading of the html files and other text resources like `eula` and `index2.html` happens outside of the localization framework in Android and the GWT web app. The code currently asks for the locale explicitly to get the language code, e.g. "en" or "fi" and then looks for the corresponding file, e.g., help.html becomes help_fi.html.  This is not a great system and we should rework it into a shared component or find another way to fit into the platform's respective localization frameworks. 

Right now this is implemented as a generic resource lookup class, [LocaleHelper](http://code.google.com/p/paco/source/browse/Shared/src/com/google/paco/shared/client/LocaleHelper.java?name=develop) that is shared between Android and GWT. There are corresponding subtypes [GWTLocaleHelper](http://code.google.com/p/paco/source/browse/Paco-Server/src/com/google/sampling/experiential/client/GWTLocaleHelper.java?name=develop) and [AndroidLocaleHelper](http://code.google.com/p/paco/source/browse/Paco/src/com/google/android/apps/paco/AndroidLocaleHelper.java?name=develop) that deal with the differences in how each platform gets the language for the locale.

### Web app (Server) Resource Files

The GWTLocaleHelper is an abstract, generic class that makes it easy to vary the resources returned based on the locale by subclassing to create a helper with locale support for the explicit resource type you need. For instance, the HomePageLocaleHelper loads the homepage when the user is not logged in
    class HomePageLocaleHelper extends GWTLocaleHelper<HTML> {
    
        protected HTML getEnVersion() {
          return new HTML(resources.indexHtml().getText());
        }
      
        protected HTML getJaVersion() {
          return new HTML(resources.indexHtml_ja().getText());
        }
        
        protected HTML getFiVersion() {
          return new HTML(resources.helpHtml_ja().getText());
        }
    
      };

The places where these resource-loading hacks currently happens are:
  *[Main](http://code.google.com/p/paco/source/browse/Paco-Server/src/com/google/sampling/experiential/client/Main.java?name=develop) - in the loadLogin method it looks for the proper language file to show on the website when the user is logged out.
     private void loadLogin() {
        HTML index2Html = new HomePageLocaleHelper().getLocalizedResource();

  *[HelpPage](http://code.google.com/p/paco/source/browse/Paco-Server/src/com/google/sampling/experiential/client/HelpPage.java?name=develop) - The user's guide loader for the web app.

### Android Resource Files

On Android, we have the AndroidLocaleHelper as an abstract, generic class for subtyping to produce the particular type of localized resource you need. It is used in the following places.

- [WelcomeActivity](http://code.google.com/p/paco/source/browse/Paco/src/com/google/android/apps/paco/WelcomeActivity.java?name=develop) - Loads the proper About page html file.
- [HelpActivity](http://code.google.com/p/paco/source/browse/Paco/src/com/google/android/apps/paco/HelpActivity.java?name=develop)- Loads the proper user's guide html file.
- [Eula](http://code.google.com/p/paco/source/browse/Paco/src/com/google/android/apps/paco/Eula.java?name=develop) - Loads the End User License Agreement screen on install with the appropriate text file.

**Note** Be sure to add the utf-8 headers and set the encoding of all files to utf-8.

To set file headers for html 4 and html 5, add meta tags to the head section:
    <meta charset="UTF-8">
    <meta http-equiv="Content-type" content="text/html;charset=UTF-8">