# Welcome to the metrics-models wiki!
This is the draft metrics model for Conversion Rate. 

## Conversion Rate - Roadmap
Currently the aim is to make the workflow smoother for Github, create a visualization, and flesh out the documentation for the config file.
Next, we will add a few more contribution types, including to distinguish leadership roles, both manually and by trace data.

## Conversion Rate - Types of Contributions Supported (by platform)
1. **Github:** Creation of issues, creation of PRs, various actions taken on "Github Issues" (aka either a PR or an Issue), comments on both issues and PRs. Supports some, but not all of https://docs.github.com/en/developers/webhooks-and-events/events

    ```
    'issue_event_types_considered': ['CreatedEvent', 'AddedToProjectEvent', 'ClosedEvent', 'LabeledEvent', 'CrossReferencedEvent',
                        'MovedColumnsInProjectEvent', 'RemovedFromProjectEvent', 'UnlabeledEvent']
            
    'pull_request_event_types_considered': ['CreatedPREvent', 'PullRequestReview', 'MergedEvent']
    'issue_comment_event_types_considered': ['UpdatedCommentOnIssueEvent']
    'pull_request_comment_event_types_considered': ['CommentedOnPREvent', 'UpdatedCommentOnPREvent']
    ```
2. **Others coming soon**



## Conversion Rate - Example Calculation Intervals Explained
<img width="861" alt="Screen Shot 2022-08-26 at 6 11 24 PM" src="https://user-images.githubusercontent.com/70232089/187008479-2e53ae9d-40cf-48b0-b457-e56029154b9d.png">

