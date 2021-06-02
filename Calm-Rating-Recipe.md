This guide will help you configure Promptimizer to ask for ratings after a user likes/favorites an item in your app. The Calm app has [seen sustained rating growth](https://www.linkedin.com/posts/behrensfede_ever-wondered-how-headspace-has-managed-to-activity-6760292430651654144-6YXB) using this approach, documented in the diagram below. For more rating ideas, check out our [complete rating recipe list](https://github.com/promptimizer/promptimizer-android-sdk/wiki/ratings-recipes).

<img src="https://user-images.githubusercontent.com/140911/120509621-86831d00-c37d-11eb-94e6-8388cfe9b38a.png" alt="Promptimizer - Calm Android App Ratings Recipe" width="900"/>

## Promptimizer Configuration
If you've never configured Promptimizer before, check out our [Firebase Configuration guide](https://github.com/promptimizer/promptimizer-android-sdk/wiki/firebase-configuration).

Here's how you can configure Promptimizer to work similarly to Calm.

### Sentiment Configuration

We first want to learn how many times our happiest users have favorited items in our app. To do this, we will set an [Analytic User Property](https://firebase.google.com/docs/analytics/user-properties?platform=android) in Firebase to keep track of the number of liked items in our app. In the case of Calm, they trigger this logic after a user has favorited a session from any screen. For example:

After 1 like:
`firebaseAnalytics.setUserProperty("favorites", 1)`

After 10 likes:
`firebaseAnalytics.setUserProperty("favorites", 10)`

Experiment name: `Sentiment Prompt - User favorited 3+ items`

Targeting: 5% of users and User Property `favorites > 2`

Goals: `sentimentPromptPositiveButton` (add this as a new event if it's not already listed in the drop down menu)

Parameter for baseline/variants: promptToShow

Baseline: Leave this as (empty string)

Variant A (3+ favorites): `{"type":"sentiment","location":"favorite-button","title":"Do you love our app?","positive_button":"Yes","negative_button":"No"}`

You can then create an a new test for any favorite value you wish to test.

And lastly, after the user has favorited an item, you can now show the user a sentiment rating prompt:
```
Promptimizer.getPrompt( “favorite-button”) { prompt ->
  Promptimizer.showPrompt(activity, prompt)
}
```

A small portion of your users now have a chance to see the sentiment prompt if they favorite three or more items.

### Rating Configuration

Once you've found your happiest users at a certain favorites value, you can ask them to rate your app at that point in time. In this case, if we found our happiest users favorite three items, we can show the rating prompt at this point in time. Here is the A/B experiment to perform.

Experiment name: `Rating Prompt - User favorited 3+ items`

Targeting: 5% of users and User Property `favorites > 2`

Goals: You can use any metric (e.g., Retention (15+ days)) since we only want to show the rating prompt at one location.

Parameter for baseline/variants: promptToShow

Baseline: Leave this as (empty string)

Variant A (3+ favorites): `{"type":"rating","location":"favorite-button"}`

A small portion of your users now have a chance to see the rating prompt if they favorite three or more items.