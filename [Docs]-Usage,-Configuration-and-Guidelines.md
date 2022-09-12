## Setup
1. Follow GrimoireLab tutorial for developer setup https://chaoss.github.io/grimoirelab-tutorial/docs/getting-started/dev-setup/. Using the script is helpful to clone the repositories, and if a more flexible version of the provided script is needed (with support for cloning into organizations) I have included one in my GSOC repository. Alternatively, setup is possible by using Poetry. The key is to have all GrimoireLab component repositories cloned, Docker set up properly, and a virtual environment with the correct dependencies installed.
2. You can run micro mordred or regular SirMordred (additional info can be found here https://github.com/grimoirelab-gitee/grimoirelab/wiki/How-to-run-grimoirelab-gitee%3F). Micro Mordred is sufficient provided you provide the backends as arguments manually.
3. To collect data from Github, make sure the `github`, `github2:issue`, `github2:pull`, and `githubql` backends are run first (including enrichment). Make a note of the enriched index names.
4. Clone this repository in the same place other grimoirelab components are cloned to.
5. Set your parameters in the `conf.yaml` file. An example config file can be found here: [conf.yaml](https://github.com/mabelbot/metrics-models/blob/main/conf.yaml), and the guidelines are found below.
6. Run `conversion_rate.py`. Each run can calculate a series of conversion rates for one type of conversion for either a single repo or a project. Multithreading can be used if multiple projects are needed - however all results will be appended to the same output index specified in the config file (postprocessing may be needed in the latter case). If you have multiple projects, you will get different output indexes and their names will be prefixed by the `final-out-index` string parameter.
7. Visualize the contents of the final out index(es) in Kibana, Kibiter or export the data to your desired visualization software.


## conf.yaml (Configuration File)

The `conf.yaml` file controls all the parameters and pre-processing filters for calculating the constituent metrics and also for the metric model algorithm. It is divided into sections that control different parts of the workflow [ workflow image tbd ] . 


| Parameter        | Description           | Required |
| ------------- |-------------| -----|
| `url`     | Elasticsearch Connection string. Example: "https://user:password@ip:port"| True |
| `general`:`json_file` | Path to .json file that contains projects and repositories to analyze (similar to GrimoireLab's `projects.json`) | True |
| `general`:`level` | String representing the level at which to analyze conversion rate. Choose from `repo`, `project`, or `community` (latter is TBD). Each repo/project specified will be enriched to its own index. | True |
| `general`:`out_index_base` | String representing the prefix of the name of the output index for the first enrich step. | True | 
| `general`:`data_sources` | Array of strings representing the data sources from `projects.json` that the conversion rate calculation should consider, and also the backends that will be used in the first enrich step. | True | 
| `general`:`run_combine` | Boolean representing if the combination (first enrich) step should be run again as well as the second enrich step. If `False`, only the aggregation (second enrich) step will be run. Useful to set to False if you only changed the `tracking-params` and/or `conversion-params` | True | 
| `tracking-params`:`tracking_interval_num_months`      | Integer number of past months the conversion rate calculation should take data from. In other words how far should it "look back" for valid contributions?      | True |
| `tracking-params`:`from_date`| String `YYYY-MM-DD` that the conversion rate should start tracking contribution data from. Otherwise, if not provided, defaults to date of first contribution in repo/project/community. | False | 
| `conversion-params`:`denominator-cutoff`| Integer Minimum number of contributions needed to reach lower level for this conversion rate. If you do not want to use a cutoff-based method, leave it as 1. | True |
| `conversion-params`:`numerator-cutoff`| Integer Minimum number of contributions needed to reach higher level for this conversion rate. If you do not want to use a cutoff-based method, leave it as 1. | True |
| `conversion-params`:`final-out-index`| String base name for the output index for this conversion rate time series calculation  | True |
| `conversion-params`:`denominator_events`| List of string names of events that should be considered as contributions for the lower level for this conversion rate. If you do not want to use an action-based method, leave it as all possible events (can find a list on the Home page of this wiki). | True |
| `conversion-params`:`numerator_events`| List of string names of events that should be considered as contributions for the higher level for this conversion rate. If you do not want to use an action-based method, leave it as all possible events (can find a list on the Home page of this wiki). | True |
| `conversion-params`:`allow_multiple_conversions` | Boolean representing if the same person should be allowed to convert multiple times. | True | 
|`conversion-params`:`append`| Boolean representing if the results should be concatenated to the existing final index or not (aka start over) | True |
| `github-params`:`github_index` | String name of index containing enriched `github` backend data | True |
| `github-params`:`githubql_index` | String name of index containing enriched `githubql` backend data | True |
| `github-params`:`github2_issues_enriched_index` | String name of index containing enriched `github2:issue` backend data | True |
| `github-params`:`github2_pull_enriched_index` | String name of index containing enriched `github2:pull` backend data | True |
| `github-params`:`level`| String - one of 'repo', 'project', or 'community' representing what level to analyze results on. | True |

## Conversion Rate Enricher Info
General info about this enricher: 
This enricher is used for calculating the Conversion Rate metric model. It is best used in conjunction with enrichers for other platforms, e.g. other than Github. This is the Github enricher. 

Rich data obtained from raw:
- Github
- GithubQL (Events)
- Github2 
- Processes the following information about issues: 
    - Issue author, issue author date/time.
    - Issue events, their Github login and also date of event occurrence obtained through the timeline
        - List of valid actions: https://docs.github.com/en/developers/webhooks-and-events/events/issue-event-types
        - This API endpoint will be useful: https://api.github.com/repos/chaoss/augur/issues/49/timeline
    - Reactions on the original issue, Github login of reactors and date of event
- Processes the following information about pull requests:
- Processes the following information about repositories * (what is the purpose of repo enriching?)


TODO
- Integrate the timeline occurrence into the raw data fetching instead of workaround

## projects.json Configuration File)
Similar to https://chaoss.github.io/grimoirelab-tutorial/docs/getting-started/projects-json/. 

The structure is slightly more constrained, as it stands. Project names MUST be specified, even if using the repo level - for naming conventions to work properly. If using repo level, the project name will not be used for anything beyond index naming convention.

## Visualizing Results (Kibiter/Kibana example)
tbd