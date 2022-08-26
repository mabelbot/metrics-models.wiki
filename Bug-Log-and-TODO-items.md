* **Bug: Users Not Found in SortingHat During Processing of `github2` data**
    * Status: Investigating
    * Description of bug: `github2` contains data from users' comments on Github issues. It seems that when the github2:issues backend is run, there is no entry for these users in SortingHat. When the metrics model enrichment code runs, it cannot find these users in SortingHat through its api. Thus, `uuid`s cannot be known for these people, and they cannot be aggregated. Currently, their usernames are standing in for their `uuid`s. 


