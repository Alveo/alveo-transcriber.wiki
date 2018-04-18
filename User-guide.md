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

**Note:** Only the selected audio source will ever be downloaded. This is important to know if you need to cache multiple audio sources.
# Transcribing
## Layout
The transcribing screen will present to you the following:
* The identifier of the chosen item.
* The toolbar, containing controls to: exit, export and utilise external services such as the auto segmentor.
* A waveform. This is where you can create, resize and edit regions by dragging your mouse (or finger for touch supported devices) along the waveform.
* Player controls: pausing, playing, zoom and repeat last X seconds.
* The transcription area. This is where when you have some segments created on the waveform, you will see areas to fill in text, replay or delete segments.
## Hotkeys
The transcriber makes use of `tab` and `shift`-`tab` to go to the next and previous segment respectively. The `escape` key can be used to replay the current segment.

You can check/uncheck the autoplay checkbox to determine whether selecting another segment will make it play automatically.
## Autosegment
The transcriber makes use of an additional Alveo service to automatically segment audio files for your convenience. Use of this service requires an active internet connection. To use the autosegmentor, click the `Autosegment` button at the top of the transcriber view. Please take important note of the dialogue that warns you that any existing transcriptions on the item you are transcribing, will be replaced by what the service produces.
## Saving & Exporting
Data including transcriptions will get saved locally inside of your webbrowser offline cache. Transcriptions can be exported from the cache via the `Export CSV` and `Export JSON` buttons. Importing transcriptions is currently not possible. Saving transcriptions online is a planned feature.

**Important:** Clearing browser history may destroy your transcriptions. Please be careful when doing so.
## Mobile view
There is a basic mobile transcriber view available. The button is located next to the autoplay checkbox, at the top right of the transcription area. You can return to the list view by pushing the same button again.

The mobile view is designed to display more effectively on screens of all shapes and sizes, however it is mainly intended to be used on devices without a large screen. Swipe support to move between annotations is planned.