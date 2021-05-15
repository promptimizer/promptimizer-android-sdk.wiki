## Firebase Console Setup
N.B.: if you have not yet implemented Remote Config in your app, follow the [Get Started guide](https://firebase.google.com/docs/remote-config/get-started?platform=android).

1. Open your [Firebase Console](https://console.firebase.google.com/) and select your app.
2. Select the A/B Testing menu item, as this is where you will configure your Sentiment and Rating prompts.
3. Select "Create experiment" and "Remote Config" if this is your first Firebase A/B testing experiment.

## Sentiment Prompt
You want to show the sentiment prompt to find where you users are happiest. You can experiment with multiple locations and find your most activated users.

Here is an example configuration to test if users are happiest after completing level one vs level two of a video game:

Experiment name: `Sentiment Prompt - Level Complete`

Targeting: 5% of users

Goals: `sentimentPromptPositiveButton` (add this as a new event if it's not already listed in the drop down menu)

Parameter for baseline/variants: `promptToShow`

Baseline: Leave this as `(empty string)`

Variant A (level one):
`{"type":"sentiment","location":"level-one-completed-screen","title":"Do you love this game?","positive_button":"Yes","negative_button":"No"}`

Click "Add parameter" 

Variant B (level two):
`{"type":"sentiment","location":"level-two-completed-screen","title":"Do you love this game?","positive_button":"Yes","negative_button":"No"}`

And then finally select "Start Experiment"

Now when you call Promptimizer after level one is complete
```
Promptimizer.getPrompt( “level-one-completed-screen”) { prompt ->
  Promptimizer.showPrompt(activity, prompt)
}
```

And after level two is complete
```
Promptimizer.getPrompt( “level-two-completed-screen”) { prompt ->
  Promptimizer.showPrompt(activity, prompt)
}
```

A small portion of your users will see a sentiment prompt.

## Rating Prompt
You want to show the ratings prompt at locations you know users are happiest. You don't want to spam users though, so you should only show the rating prompt to a limited number of users and should not show the rating prompt to users who have seen it recently.

Here is an example configuration to do just that for a high score screen:

## Tracking other events