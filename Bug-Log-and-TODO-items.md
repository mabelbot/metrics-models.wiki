* **Bug: Users Not Found in SortingHat During Processing of `github2` data**
    * Status: Investigating (08/25/2022)
    * Description of bug: `github2` contains data from users' comments on Github issues. It seems that when the github2:issues backend is run, there is no entry for users who have ONLY a comment contribution from `github2` in SortingHat. When the metrics model enrichment code runs, it cannot find these users in SortingHat through its api (by term only). Thus, `uuid`s cannot be known for these people, and they cannot be aggregated. Currently, their usernames are standing in for their `uuid`s. This causes the `actor_id` field in the final combined index (the one which is input for the metric model) to contain a mix of SortingHat `uuid`s and usernames now. There is a secondary Bug where some of these people are not showing up in the final index. One of which is `ElizabethN` (90 out of 273 are making it into the final index).

* **Bug: '_source.issue_title_analyzed' not found in `github2` schema**
    * Status: Investigating (08/25/2022)
    * Description of bug: This field is shown in the schema here https://github.com/chaoss/grimoirelab-elk/blob/master/schema/github2_issues.csv but does not exist in one or more of the documents ingested during metric model enrichment. 

* **Bug: Not all items uploading to Elasticsearch for github2 PR request comments during MM enrichment**
    * Status: Fixed (08/26/2022)
    * Description of bug: While running the index combine for github2 PR request comments, there are 1208 hits (for the Augur test set) but there are only 473 making it into the final index. As I suspect, this is due to non-unique perceval UUIDs being used - resulting in 1 comment per PR. These comments will have a uuid generated with md5 hash (prefixed by the original perceval ID) before they are added to the final index.

* **Bug: Missed PR Comments**
    * Status: Investigating (08/26/2022)
    * Description of bug: While running the index combine for github2 PR request comments, only some of the discussion is captured for a given PR. For example only these are showing up for 940, but there are more. So there are not really any missed PR request comments, but we need to make sure the other backends were able to retrieve these for total completion. This may be due to the fact the initial PR also contains an issue (https://github.com/chaoss/augur/pull/940#issue-713099296) and also "issuecomment" type comments (example: https://github.com/chaoss/augur/pull/940#issuecomment-703302800)


```
https://github.com/chaoss/augur/pull/940#discussion_r499272394
https://github.com/chaoss/augur/pull/940#pullrequestreview-501645443
https://github.com/chaoss/augur/pull/940#discussion_r499272056
https://github.com/chaoss/augur/pull/940#pullrequestreview-501645568
https://github.com/chaoss/augur/pull/940#pullrequestreview-501645269
https://github.com/chaoss/augur/pull/940#discussion_r499279636
https://github.com/chaoss/augur/pull/940#pullrequestreview-501651563
https://github.com/chaoss/augur/pull/940#discussion_r499272241
```


* **Bug: Missed PR Comments**
    * Status: Investigating (08/26/2022)
    * Description of bug: While running the index combine for github2 PR request comments, only some of the discussion is captured for a given PR. For example only these are showing up for 940, but there are more. So there are not really any missed PR request comments, but we need to make sure the other backends were able to retrieve these for total completion. This may be due to the fact the initial PR also contains an issue (https://github.com/chaoss/augur/pull/940#issue-713099296) and also "issuecomment" type comments (example: https://github.com/chaoss/augur/pull/940#issuecomment-703302800)
  
## TODO
* Add in 2-way contribution attribution (for Github assignees)
* Decide which date to unify contributions on (created_at, updated_at, or grimoire_creation_date)
* Decide which field to use for uuid on `github_es_out.bulk_upload`
* Write test to determine no duplicate contributions, and also no missed ones
* Refactor `metrics_model_combine_indexes_github`