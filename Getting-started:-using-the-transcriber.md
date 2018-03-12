# Getting started
## Preparation
The transcriber makes use of the [Alveo Virtual Laboratory](https://app.alveo.edu.au/) to provide a library of speech and language data. If you haven't already, you should [register an account](http://alveo.edu.au/help/getting-access-to-alveo-and-galaxy/accessing-alveo/).

Registering an account allows you to:
* authenticate the transcriber application
* create item lists to work with
* work with item lists shared by other users

When your account is ready for use, you will be able to access the transcriber.

## Authentication
Point your browser to [https://alveo.github.io/alveo-transcriber/](https://alveo.github.io/alveo-transcriber/). The transcriber uses OAuthenciation to securely connect with the Alveo website, so you will find that once on the transcriber page you will be requested to log in, and you will be redirected to the Alveo website to do so.

If it is your first time using the application, you will be prompted to allow the application to access non-sensitive user data.

**Note:** This transcriber is a self-contained frontend application that only receives user data, it does not share or send it in any shape or form. The transcriber may make use of additional services to enable features such as automatic segmentation, but communicates with these services only with information known on both ends.
## Accessing data
After signing in, you should be prompted to `Download Alveo data`. Please press that button to continue.

When the download is complete, you should have a view of all of your item lists, as well as ones shared by other users. The Alveo service makes use of these itemlists to work with data. Currently, the transcriber does not support a means of working with items that are outside of a list. To create a list, you will have to head to the main Alveo website ([https://app.alveo.edu.au/](https://app.alveo.edu.au/)) and proceed to one of the collections.

## Caching
The transcriber works as offline-first application. This means the transcriber will cache the data that gets downloaded as you use the application. The main advantage of this means that you can take the transcriber with you where you go even if you do not have reliable (or any) internet access, assuming you have downloaded the data in advance.

Once you have data to work with, you won't be prompted to log in unless you attempt to download some data which has not yet been cached. The application will prompt you to optionally log in to download data, otherwise you can safely click off the dialogue and continue with another activity.

## Preparing to transcribe
Start by selecting an item list then finding an item you wish to subscribe. The application supports searching by identifier/name and is important to use when working with large amounts of data.

Once the data has been downloaded, you will note that there is an audio source dropdown available. By default, the most preferred audio source has been selected for you. If you need to change the audio source, do so in this area. Changing the audio source will not reset your transcriptions and you will be able to work with the same set regardless of which audio source you have selected.

Once ready, click the Transcribe button.

## Transcribing