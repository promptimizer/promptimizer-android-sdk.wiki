## Headspace Rating Recipe
This guide will help you configure Promptimizer to ask for ratings after a user uses your app for a certain number of minutes. The Headspace app has [seen great rating growth](https://www.linkedin.com/posts/behrensfede_ever-wondered-how-headspace-has-managed-to-activity-6760292430651654144-6YXB) using this approach, documented in the diagram below. For more rating ideas, check out our [complete rating recipe list](https://github.com/promptimizer/promptimizer-android-sdk/wiki/ratings-recipes).

<img src="https://user-images.githubusercontent.com/140911/119006505-4a939500-b945-11eb-8c8f-9d65cf0b41c1.png" alt="Promptimizer - Headspace Android App Ratings Recipe" width="900"/>

## Promptimizer Configuration
If you've never configured Promptimizer before, check out our [Firebase Configuration guide](https://github.com/promptimizer/promptimizer-android-sdk/wiki/firebase-configuration).

Here's how you can configure Promptimizer to work similarly to Headspace.

### Sentiment Configuration

We first want to see the length of time our happiest users have used the app. To do this, we will set an [Analytic User Property](https://firebase.google.com/docs/analytics/user-properties?platform=android) in Firebase to keep track of the number of minutes a user has used our app. In the case of Headspace, they track the number of minutes a user has meditated. They persist this value in the app and increment it each additional minute meditated. For example:

After 1 minute of meditation:
`firebaseAnalytics.setUserProperty("meditation_minutes", 1)`

After 20 minutes of meditation:
`firebaseAnalytics.setUserProperty("meditation_minutes", 20)`

Experiment name: `Sentiment Prompt - User Used App for 20 Minutes`

Targeting: 5% of users and User Property `meditation_minutes > 20`

Goals: `sentimentPromptPositiveButton` (add this as a new event if it's not already listed in the drop down menu)

Parameter for baseline/variants: promptToShow

Baseline: Leave this as (empty string)

Variant A (20 minutes): `{"type":"sentiment","location":"meditation-screen-complete","title":"Do you love our app?","positive_button":"Yes","negative_button":"No"}`

You can then create an a new test for any other minutes value you wish to test.

And lastly, on your meditation complete screen, you can now show the user a sentiment rating prompt:
```
Promptimizer.getPrompt( “meditation-screen-complete”) { prompt ->
  Promptimizer.showPrompt(activity, prompt)
}
```

A small portion of your users now have a chance to see the sentiment prompt if they meditated for 20 minutes.

### Rating Configuration

Once you've found your happiest users at a certain minutes value, you can ask them to rate your app at that point in time. In this case, if we found our happiest users at 20 minutes of meditation, we can show the rating prompt at this point in time. Here if the A/B experiment to perform.

Experiment name: `Rating Prompt - User Used App for 20 Minutes`

Targeting: 5% of users and User Property `meditation_minutes > 20`

Goals: You can use any metric (e.g., Retention (15+ days)) since we only want to show the rating prompt at one location.

Parameter for baseline/variants: promptToShow

Baseline: Leave this as (empty string)

Variant A (20 minutes): `{"type":"rating","location":"meditation-screen-complete"}`

A small portion of your users now have a chance to see the rating prompt if they meditated for 20 minutes.