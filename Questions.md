## Questions
* 08/24 Schema github2 doesn't have the issue_title_analyzed field, even though it seems like it should https://github.com/chaoss/grimoirelab-elk/blob/master/schema/github2_issues.csv
* Field is_github_comment in `github2` schema - when is it used if there are no pull requests fetched?
* For enrichment `github2` - is review_comment the only type of comment there will ever be on a pull request? 
* How many levels (project/project1) should be used?
* Are the following covered by any backends: https://github.com/chaoss/augur/pull/940 has a good example for the test set (and also https://github.com/chaoss/augur/pull/594)
    * Requesting a review
    * Approving changes
    * Mentioning a PR or issue
    * Changing the base branch
    * Deleting branches
    * Self assigning a PR
* What is *  'issue_index': Issue index in https://github.com/grimoirelab-gitee/metrics_model
 