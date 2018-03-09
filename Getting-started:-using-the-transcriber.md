# Getting started
## Preparation
The transcriber makes use of the [Alveo Virtual Laboratory](https://app.alveo.edu.au/) to provide a library of speech and language data. If you haven't already, you should [register an Alveo account](http://alveo.edu.au/help/getting-access-to-alveo-and-galaxy/accessing-alveo/).

Registering an account allows you to:
* authenticate the transcriber application
* create item lists to work with
* work with item lists shared by other users

When your account is ready for use, you will be able to access the transcriber.
## Authentication
Point your browser to [https://alveo.github.io/alveo-transcriber/](https://alveo.github.io/alveo-transcriber/). The first time you run the application on a device you will firstly be prompted to log in. The transcriber uses OAuthenciation to securely connect with the Alveo website, so you will find that you have been redirected there to proceed with the login process.

If it is your first time using the application, when you have signed in the Alveo website will ask if you wish to give permission to access your account data. You should approve this request.

**Note:** alveo-transcriber is a self-contained frontend application that only receives user data, it does not share or send it in any shape or form. The transcriber may make use of additional services to enable features such as automatic segmentation, but communicates with these services only with information known on both ends.
## Caching
As the transcriber is an offline-first application, it will cache the data that gets downloaded as you go. The advantage of this means that you can take the transcriber with you where you go, even if you do not have reliable (or any) internet access, assuming you have downloaded the data in advance.

After signing in, you should be prompted to `Download Alveo data`. Please press that button to continue.

When the download is complete, you should have a view of all of your item lists, as well as ones shared by other users. The Alveo service makes use of these itemlists to work with data. Currently, the transcriber does not support a means of working with items that are outside of a list. To create a list, you will have to head to the main Alveo website ([https://app.alveo.edu.au/](https://app.alveo.edu.au/)) and proceed to one of the collections.
## Transcribing
WIP