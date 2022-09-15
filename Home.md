<p align="center">
  <img src="https://user-images.githubusercontent.com/70232089/188285310-96a83c5a-ac75-4aea-a631-4e016e6d770f.png"/>
</p>
<h2 align=center> Welcome to the Conversion Rate metrics-models wiki! </h2>

This is the homepage for CHAOSS' new draft metrics model for Conversion Rate. The issue this resolves is [Issue 305](https://github.com/chaoss/community/issues/305). Code references implementations in https://github.com/grimoirelab-gitee/metrics_model. This also serves as the Work Product page for the GSOC Project "A Novel Implementation of Conversion Rate Metric Model in CHAOSS Software".


> From Issue #305:

> The conversion rate seeks to answer the question: What are the rates at which new contributors become more sustained contributors?

> The conversion rate metric is primarily aimed at identifying how new community members become more sustained contributors over time. However, the conversion rate metric can also help understand the changing roles of contributors, how a community is growing or declining, and paths to maintainership within an open source community.

Objectives (why)
* Observe if new members are becoming more involved with an open source project
* Observe if new members are taking on leadership roles within an open source project
* Observe if outreach efforts are generating new contributors to an open source project
* Observe if outreach efforts are impacting roles of existing community members
* Observe if community conflict results in changing roles within an open source community
* Identify casual, regular, and core contributors


**Mentors:**
Thank you to my mentors Yehui Wang, Sean Goggins, and Venu (and the rest of the CHAOSS team!) who helped me complete this project smoothly and helped me explore new directions. This project and its continuation beyond GSOC 2022 would not have been possible without them. 


## Conversion Rate - Roadmap
This repository currently contains the code for the conversion rate metric model itself, and a proposed testing framework for metric models. It will be integrated into the Chaoss Compass after work on the Chaoss Compass foundations is completed. It currently is available as an optional, standalone plugin to the GrimoireLab stack. It also should be cross-checked with its parallel implementation by @Tieway59 prior to integrating it.

Currently the aim is to make the workflow smoother for Github, create a more flexible and fully featured visualization, and flesh out the documentation for the config file - then add more data sources and a manual data input, and maybe a conversion rate config file generator tool. There are some non-essential bugs to fix as well - however they do not impact the conversion rate as is and are largely just quirks. 

Next, we will add a few more contribution types, including to distinguish leadership roles, both manually and by trace data (also allowing more developer levels). Integration of this metric model (and others) as a part of Chaoss Compass (https://github.com/open-metrics-code) is planned in the near future.

The code can be easily tweaked to work with CHAOSS' Augur Stack in the future. 
May have to bundle a sortinghat tools module with the Metric Model.
Currently, each run of the metric model code will calculate ONE type of conversion rate (level X to level Y only, for example)

## Conversion Rate - Types of Contributions Supported (by platform)
1. **Github:** Creation of issues, creation of PRs, various actions taken on "Github Issues" (aka either a PR or an Issue), comments on both issues and PRs. Supports some, but not all of https://docs.github.com/en/developers/webhooks-and-events/events. These are the types of events tracked by the metric model currently. Each of these events can be assigned to one or more "developer funnel" levels in the `conf.yaml` file for flexible analysis. 
_Note that for `projects.json` - the data source you should put is `github` if you would like to collect any of the following data._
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
    * Example: Level d1 requirement: $1 \leq c < 10$ where $c =$ number of contributions in specified denominator tracking interval. Level d2 requirement: $10 \leq c < \infty$ where $c =$ number of contributions in specified numerator tracking interval. 
* **Action-based:** Use this mode for designating different contributor funnel levels based on what **type** of contributions they make. If not also using the cutoff-based method in conjunction (which is recommended) - the types of contributions assigned to the upper level may NOT be a superset of the lower level - or else the calculation does not make sense.
Note that these methods can be used together as well, but interpreting the results may be more difficult as there are multiple variables.

## Conversion Rate - Constraints on Multiple Conversions
1. **Multiple conversions of the same uuid over time are not permitted**, unless the option `allow_multiple_conversions` is set to `True`. The recommended value is `False` because of a scenario which can be illustrated by the following example: (it does not matter if January - June is the first collection interval for the metrics model, or there are ones before it.) Assume that person 'a6ad4707985ba75c0c932b23f5a1b4c7d6ed5bbd' made 2 qualifying D1 contributions during May, which is within the collection interval of January - June (inclusive). Then, by the end of July, the person had made 3 qualifying D2 contributions. So, this counts as a conversion for the month of July. However, when the collection interval moves to February - July - the same 2 D1 and D2 contributions will be counted again, and another conversion is recorded for the same person and the same actions in August. When `allow_multiple_conversions` is set to `False`, only ONE (the first) conversion is recorded for a given `uuid`. 


## Conversion Rate - Levels of Analysis
1. **Repo**: To be used on a single repo. 
2. **Project**: To be used on a collection of repos that comprise a project. 
3. **Community**: To be used on entire communities or organizations [to be implemented]

The keywords project and community can be the same in some cases, but not when there are multiple levels (see Kubernetes) (an example is a SIG)

## Conversion Rate - Metric Model Workflow
<img width="963" alt="Screen Shot 2022-09-07 at 11 10 57 PM" src="https://user-images.githubusercontent.com/70232089/189047454-e27cc32b-9257-4d5d-9a91-17f7bdb83d19.png">



## Conversion Rate - Example Calculation Intervals Explained
<img width="861" alt="Screen Shot 2022-08-26 at 6 11 24 PM" src="https://user-images.githubusercontent.com/70232089/187008479-2e53ae9d-40cf-48b0-b457-e56029154b9d.png">

The month offset between the numerator and denominator is to allow time for "conversions" to happen.


## Conversion Rate - Challenges and Learnings
The Conversion Rate was a very unstructured project; its free form nature was unlike any other project I had embarked on before. Going off of very little structure and having to weigh pros and cons of approaches that had nothing comparable in the codebase already was probably the most challenging part. The project was far more independent than comparable projects from educational contexts with meetings with mentors only occurring once a week. One last challenge would be understanding the Grimoirelab stack in entirety which took a bit more time than I anticipated (understanding the intricacies of code that isn't commented). The initial GSOC contributor summit was probably the most helpful collection of information and it is from there that I learned the rest of the skills needed to complete a GSOC project. I am glad I had the foresight to keep track of all bugs, questions, answers, and progress (plus writing descriptive and full commit messages, and a wiki - my first time doing a wiki) - it ended up, as always, very important even working by myself. I gained invaluable experience working on developing flexible code that others will use in the future and which also plugs into different components of its stack. 

## Functionality Developed as a part of GSoC
Over the course of Summer 2022, I was able to develop a metric model workflow that will take as input Grimoire ELK enriched data for Github, GithubQL, and Github2 enrichers, perform a combine phase (secondary enrichment) and finally, will compute a conversion rate time series which is unique to the specific configuration settings set by the user (in `conf.yaml`) - this last "enrichment" will result in data in Elasticsearch or Opensearch database for visualization. The project was divided into 4 phases - understanding enrichers/GrimoireLab codebase, writing code for the secondary enrichment, writing code for calculating conversion rate, and then incorporating more features as described in the `conf.yaml`. Developing the algorithm that calculates the conversion rate time series (over a running interval) was more complex and had more caveats than expected in the proposal so it took several weeks to nail down a flexible implementation that would fit all edge cases and a wide variety of use cases. Pilot studies and testing were run on the repo-level with GrimoireLab and Augur repositories.

