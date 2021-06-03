## Add Firebase to your project
If you have not yet implemented Firebase [Analytics](https://firebase.google.com/docs/analytics/get-started?platform=android) and [Remote Config](https://firebase.google.com/docs/remote-config/get-started?platform=android) in your app, Firebase has detailed steps in their guides. After you have added Firebase, your app will contain similar code:


In your project's top level `build.gradle`
```
buildscript {
    ...
    dependencies {
        ...
        classpath 'com.google.gms:google-services:<latest-version>'
    }
}
```

In your app's `build.gradle`
```
plugins {
    ...
    id 'com.google.gms.google-services'
}
dependencies {
    ...
    implementation platform('com.google.firebase:firebase-bom:<latest-version>')
    implementation 'com.google.firebase:firebase-config-ktx'
    implementation 'com.google.firebase:firebase-analytics-ktx'
}
```

In your app's activity/fragment (or wherever you use Firebase)
```
    val remoteConfig = Firebase.remoteConfig
    val configSettings = remoteConfigSettings {
        minimumFetchIntervalInSeconds = 3600
    }
    remoteConfig.setConfigSettingsAsync(configSettings)
    remoteConfig.fetchAndActivate()

    val firebaseAnalytics = Firebase.analytics
```

And lastly, make sure to [download](https://support.google.com/firebase/answer/7015592/download-firebase-config-file-or-object?hl=en#zippy=%2Cin-this-article) your `google-services.json` file and place in the top level folder of your app module. This will require creating a [Firebase project(https://console.firebase.google.com/) if you have not already done so.


## Open the Firebase Console
1. Open your [Firebase Console](https://console.firebase.google.com/) and select your app.
2. Select the A/B Testing menu item, as this is where you will configure your Sentiment and Rating prompts.
3. Select "Create experiment" and "Remote Config" if this is your first Firebase A/B testing experiment.

## Add a Sentiment Prompt to Remote Config
You want to show the sentiment prompt to find where you users are happiest. You can experiment with multiple locations and find your most activated users.

Here is an example configuration to test if users are happiest after completing level one vs level two of a video game:

Experiment name: `Sentiment Prompt - Level Complete Test`

Targeting: 5% of users

Goals: `sentimentPromptPositiveButton` (add this as a new event if it's not already listed in the drop down menu)

Parameter for baseline/variants: `promptToShow`

Baseline: Leave this as `(empty string)`

Variant A (level one):
`{"type":"sentiment","location":"level-one-completed-screen","title":"Do you love our game?","positive_button":"Yes","negative_button":"No"}`

Click "Add another variant" 

Variant B (level two):
`{"type":"sentiment","location":"level-two-completed-screen","title":"Do you love our game?","positive_button":"Yes","negative_button":"No"}`

And then select "Review" and "Start Experiment"

Now when you call Promptimizer after level one is complete:
```
Promptimizer.getPrompt( “level-one-completed-screen”) { prompt ->
  Promptimizer.showPrompt(activity, prompt)
}
```

And after level two is complete:
```
Promptimizer.getPrompt( “level-two-completed-screen”) { prompt ->
  Promptimizer.showPrompt(activity, prompt)
}
```

A small portion of your users now have a chance to see the sentiment prompt.

## Add a Rating Prompt to Remote Config
You want to show the ratings prompt at locations you know users are happiest. You don't want to spam users though, so you should only show the rating prompt to a limited number of user.

Here is an example configuration to do that for the high score screen after level two, which we determined from our sentiment prompt test has the happiest users:

Experiment name: `Rating Prompt - Level Two Complete`

Targeting: 5% of users

Goals: You can use any metric (e.g., Retention (15+ days)) since we only want to show the rating prompt at one location.

Parameter for baseline/variants: `promptToShow`

Baseline: Leave this as `(empty string)`

Variant A (level two):
`{"type":"rating","location":"location-two"}`

And then select "Review" and "Start Experiment"

Now when you call Promptimizer after level two is complete:
```
Promptimizer.getPrompt( “level-two-completed-screen”) { prompt ->
  Promptimizer.showPrompt(activity, prompt)
}
```

A small portion of your users now have a chance to see the in-app rating prompt.

## Rating Recipes
If you'd like to check out more advanced implementations, try one of our [rating recipes](https://github.com/promptimizer/promptimizer-android-sdk/wiki/Ratings-Recipes).