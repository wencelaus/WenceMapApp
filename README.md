# A first ArcGIS map of Kenya on Android

This early Java sample opens an OpenStreetMap basemap centred on Kenya at latitude 0.478467, longitude 37.803972 and zoom level 7. It is a small example for anyone tracing how a map gets from an Android layout to the screen.

## Follow the code

1. Open [the activity layout](app/src/main/res/layout/activity_main.xml) to find the map view.
2. In [MainActivity.java](app/src/main/java/com/wencetechnologies/wsimiyu/wencemapsapp/MainActivity.java), follow the calls that find the view, create the map with its starting viewpoint and attach the map to the view.
3. Follow the activity lifecycle methods at the end of the file to see when the map view pauses, resumes and releases its resources.

## Project environment

The [Android build configuration](app/build.gradle) declares ArcGIS Runtime SDK for Android 100.8.0, compile SDK 29 and minimum SDK 21. These are the original project settings. Compatibility with current Android Studio releases is unverified.

For a larger example, see [Android tasks and device location](https://github.com/wencelaus/WenceToDoListAppwithMap).
