# Welcome to the metrics-models wiki!
This is the draft metrics model for Conversion Rate. 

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