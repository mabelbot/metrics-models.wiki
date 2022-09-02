# Welcome to the metrics-models wiki!
This is the draft metrics model for Conversion Rate. The issue this resolves is https://github.com/chaoss/community/issues/305. Code references implementations in https://github.com/grimoirelab-gitee/metrics_model. 

## Conversion Rate - Roadmap
Currently the aim is to make the workflow smoother for Github, create a visualization, and flesh out the documentation for the config file.
Next, we will add a few more contribution types, including to distinguish leadership roles, both manually and by trace data (also allowing more developer levels). Integration of this metric model (and others) as a part of Chaoss Compass (https://github.com/open-metrics-code) is planned in the near future.
May have to bundle a sortinghat tools module with the Metric Model. Repository level
Currently, each run of the metric model code will calculate ONE type of conversion rate (level X to level Y only, for example)

## Conversion Rate - Types of Contributions Supported (by platform)
1. **Github:** Creation of issues, creation of PRs, various actions taken on "Github Issues" (aka either a PR or an Issue), comments on both issues and PRs. Supports some, but not all of https://docs.github.com/en/developers/webhooks-and-events/events. These are the types of events tracked by the metric model currently. Each of these events can be assigned to one or more "developer funnel" levels in the `conf.yaml` file for flexible analysis.
    * 'AddedToProjectEvent'
    * 'ClosedEvent'
    * 'CreatedEvent'
    * 'CreatedPREvent'
    * 'CrossReferencedEvent'
    * 'LabeledEvent'
    * 'MergedEvent'
    * 'MovedColumnsInProjectEvent'
    * 'PullRequestReview'
    * 'RemovedFromProjectEvent'
    * 'UnlabeledEvent'
    * 'UpdatedCommentOnIssueEvent'
    * 'UpdatedCommentOnPREvent'
    
2. **Others coming soon**

## Conversion Rate - Calculation Modes Possible
* **Cutoff-based:** Use this mode for numerical-based conversion rate calculation. This is the method most similar to that seen in CHAOSS metrics such as New Contributors and Occasional Contributors. 
    * Example: Level d1 requirement: $1 \leq c < 10$ where $c =$ number of contributions in specified denominator tracking interval. Level d2 requirement: $10 \leq c < \inf$ where $c =$ number of contributions in specified numerator tracking interval. 
* **Action-based:** Use this mode for designating different contributor funnel levels based on what **type** of contributions they make. If not also using the cutoff-based method in conjunction (which is recommended) - the types of contributions assigned to the upper level may NOT be a superset of the lower level - or else the calculation does not make sense.

Note that these methods can be used together as well, but interpreting the results may be more difficult as there are multiple variables.

## Conversion Rate - Example Calculation Intervals Explained
<img width="861" alt="Screen Shot 2022-08-26 at 6 11 24 PM" src="https://user-images.githubusercontent.com/70232089/187008479-2e53ae9d-40cf-48b0-b457-e56029154b9d.png">
The month offset between the numerator and denominator is to allow time for "conversions" to happen.

