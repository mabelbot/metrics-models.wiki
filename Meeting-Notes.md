## 06/17

Attendees: Tieway, Mabel, Venu, Yehui

Notes:
- This meeting was to scope out the project
- We agreed to each create an Github Organization to manage the code (example: github.com/glab-prosoul). We are to create our own organizations then fork the repositories into it, not sure which repositories we will work mostly on. Perhaps ELK but there will be work in SIGILS panels and there might be some work being done in cereslib, then later open issue in Grimoirelab
- @vchrombie has provided some insight into how he organized things: His project tracker is this github.com/vchrombie/gsoc. You can also write blog posts, github gists, dev.to, etc. and you can send the report to the slack channel etc
- Tieway will use Gitee and Mabel will use Github as data source
- Venu shared some of his best practice tips for GSOC
- The goal this summer is to try to achieve what you have proposed, ideally you want to have it merged to CHAOSS organization
- About the role of the Jupyter notebook in MMs: Jupyter is to give you instructions. But first you have to set up the models using the software platform to fetch and analyze the data. Then you can use the notebook to explain that in a good way for people. Notebook only good at doing simple user friendly visualization with markdown. 
- First thing to do for this project: First thing is to implement in GML and visualize your data on any format tools like kibana, grafana, or open search dashboards thats the things we first need to do. Store in database. 


Link to Yehui's meeting minutes for this meeting (available on Slack as well):  https://docs.google.com/document/d/1Pbl16AL9KL25xh3zThOcWWsQCfOk9yGWuLanXX_mkfM/edit?usp=sharing

Action Items:
- Mabel and Tieway meet again on Sunday
- Schedule weekly meetings at this time (Friday for me) with the entire group
- Write weekly report and ping mentors. Ping them for reviews as well, or anything else. Even though we havent done much work. Just write what we have discussed. How are you going to start? etc.




## 06/19
Attendees: Tieway, Mabel


Notes:
- Tieway would like to update proposal to be more in line with metric **model**
- Mabel would like to update proposal given new work in the Metrics Models WG that occurred after GSOC application deadline, as well as clarify anything that is not going to be possible this summer and fine-tune the proposal
- Both of us are worried about the scope of such a project being too large if completed individually
- Both of us are worried about there being two different implementations
- We both would like to hear more about the final goal of the MM from Yehui



Action Items:
- Meet with Yehui
- Meet with individual mentors or together to get our proposals reviewed

## 06/20
Attendees: Sean, Mabel

Notes:
- Sean has brought up the possible coordination cost of this project, citing that:
    - Yehui is responsible for metric model, and he’s already been working with the student
    - Yehui has the clear vision, may be difficult to keep up due to timezones
- We are working on an unstructured problem plus working with 2 students - a different experience compared to other GSOC iterations. Thus, we do not need to worry about taking time for logistics and coordination. 
- Plan to meet again tomorrow at the same time, ideally with Yehui and Tieway (but if not, we will still meet). We also plan a meeting to walkthrough Grimiorelab in the context of this project with Venu. Sean can attend this because he would like to be more familiar with Grimoirelab as well. This meeting can be held in parallel to the former, or after.
- Sean is at OSSNA this week but can try to meet every day at this time slot. 

Action items:
- Identify areas where I am "stuck" in understanding Grimoirelab/knowledge gaps

## 06/21
Attendees: Sean, Yehui, Tieway, Mabel

- Design - Yehui has designed with his team
- Gathering data to build the model 
- Use ELK stack to shape and make the data available to people in the form of a MM
- Sean can set up technical understanding of components
- Talk with Venu on Slack. Work with ELK stack would be my work to make it function
- With tieway - Also do design work or implementation blocks together if desired. 
- More than 1 valid solution for a metrics model
- Not a competition but 2 different perspectives, will help flesh out what the MM really is
- Conceptual and user design
- Proceed with proposal for software design
- Free and open sharing with Tieway, exchange notes
- Help each other with technical things, but at the end of the day have 2 independent solutions
- As a side thing, use the Slack channel
- ELK Stack setup , getting started 
- Software design and what you implement will be independent, even if you build the same thing. It will be originiating from different data.

GrimoireLab setup:
- This should be the next step
- https://chaoss.github.io/grimoirelab-tutorial/docs/getting-started/dev-setup/
- Metrics can be implemented using ELK stack.
- https://github.com/chaoss/grimoirelab-elk/blob/master/grimoire_elk/enriched/github.py
    - for example. you can see the metrics implemented with github data source in https://github.com/chaoss/grimoirelab-elk/blob/master/grimoire_elk/enriched/github.py
- Where to put the MM?
    - Can go in same place as metrics, but be more refined
    - Already know how to ingest data, but how to calculate the result of the metrics model. And where to put this solution. And there are several ways to handle it. First way is setup an independent project to store this metrics model solutions, or you can keep up with the solution similarly like "studies". 
    - independent new repo to have metric model or define it to study part 
    - plugin? imported?
    - kind of like plugin module which contains metrics models
    - in current GML for studies, it only support unique data source. But in MM we need multiple data sources 
    - Is there an example of such a plugin? Yehui can provide an example of one this week. He already has done it in his team.
        - Yehui says "For the metric model part, I will send the template of repo. The repository of metric model which is able to integrate with Grimirelab" 

Action Items: Design + Data Collection
- Get proposal reviewed with suggestions to make it more feasible (tag Sean)
- Create fork, make changes in the links you can see up there ^ (Sean sent them in Slack)
- Flesh out design work more. "You can start from design work and metric data collection."
- Collect data for some set of metrics using Perceval. Follow design patterns for additional Github data sources so you can add your own Github endpoints. 
- Check the template that Yehui sends (later this week)

## 06/24
Attendees: Yehui, Mabel, Taiwei, Venu

Notes:
- In grimoirelab-elk / grimoireelk/utils.py line 240 you will find that github is mapped to these connectors 
- Connectors - githubocean is raw, github is perceval, githubenrich is enrich, and githubcommand is again perceval?
- - class githubEnrich is the starting point of the github enricher
- def get_rich_item is the first step - the item stores the issue/pr json - each item is a pr/issue etc that item will be loaded into item variable and then the process starts
- there are some common things for the 3
- then , def enrich issue, or enrich PR
- then you have uploading to elastic search. it should be line 426 (max amount is 100 or 200 defined at top). You can see the bulk upload on line 428
- The enriched PRs now go into elastic search 
- You can add an enricher, but only enricher changes on line 240 (can copy line 240 and just change the enricher)
- you can just change the enricher and change the entries OR just change it directly
- Create a new enricher  - how to test if its workign? Some names to name enrichers are github_mm_enricher, etc. You can copy paste github enricher and building on top of it as well!
- Trigger it from micro.py and debug to get a sense of how the code flows
- once enrichers in place you need not test w/ SirMordred, can use Micromordred 
- Gitqm is one of the new enrichers built by @vchrombie, which he built on top of the github enricher
- you need to step into the enricher you have to collect enough data that match up with your metrics
- If you find some data is missing in the current implementation of git/github you may add some code 
- you can trigger one by one 
- python doc model file . this code will handle 2 parts - first, use a lot of query language supported by Elasticsearch to find out the data from elasticsearch. Then, based on your algorithm for MM CR then you calculate the result
- main or run will trigger it

Action Items: Design + Data Collection

## 07/01
Attendees: Yehui, Tieway, Mabel

Notes:
- Brief meeting to discuss the flow of code

Action Items: 
- Open issues about Grimoirelab packages not found

## 07/08
Attendees: Yehui, Tieway, Mabel

Notes:
- The usual Thursday meeting did not happen due to no one able to attend
- Discussed the difference between creating an entire new Perceval backend and just modifying the enrichers
- How to run in development mode: https://github.com/grimoirelab-gitee/grimoirelab/wiki/How-to-run-grimoirelab-gitee%3F (IN DEVELOPMENT MODE so we can change the github.py to do the code changes, instead of making a github3.py, for example)
- Go over config files for GrimoireLab Sir Mordred. 
- Go over alias concept
- after you enrich all data sources independently, then you add the code logic in the metric model, add such logic into the metric model (each of single document only stores 1 issue)
- We can add some code in a study - set up a new study specifically for the issue OR don’t use studies but put in metric model. The key point to note here is that studies only consider 1 data source
- Organize it hierarchically divide into submodules
- Yehui currently use pandas to handle the data - not everything has to be a query 
- For the issue handling you can add a specific study for issue contributions and put it as a study in the enrich part. This is if it can be reused for the conversion rate and other metrics too. So after coding you can put the studies in different places and look for common parts you can pull out

Action Items: 
- Talk with Taiwei about studies 

## 07/22
Attendees: Yehui, Mabel
* Discuss sorting hat bug (disparate uuid) and how to fix it temporarily
* Discuss how to unify identities in the future (example - FreeIPA)

## 07/29
Attendees: Yehui, Mabel
* Discuss initial implementation of Conversion Rate (bare bones) and demonstrate preliminary visualization

## 08/05
Attendees: Yehui, Mabel
* Discuss Conversion Rate scenario "bugs" (how to deal with reconversions, showing the absolute number of conversions per month, idea of lag time)

## 8/12
Attendees: Yehui, Mabel
* TO DO: add support for more roles and also integrate Github2 data (include config file implementation)
    * Send mail to Taiwei (CC: Yehui, Sean, Venu) to see if we can have additional sync up and provide progress.
        * Fridays? Weekend? Send mail today.
    * Consider to make work to be ended before GSOC (think about endpoint for GSOC, I already begin thinking about this)
    * Testing:
        * Not that high priority, but can look at Perceval. Unit test is one way of verification but there are more other ways. integration/module

## 8/19
Attendees: Yehui, Mabel
* Show effect of a 6 month lag time on the final visualization
* We already have a name for it, Chaoss Compass https://github.com/open-metrics-code/compass-metrics-model
* We are going to make it public by end of this year around november
* In that time I think it would be good to involve your MM into the service
* Before we do this, we are working in this organization called open-metrics-code
* Discuss TODO items for GSOC submission preparation and visualization. (see TODO file)


## 8/26
Attendees: Yehui, Mabel
* Show work done this week
* File Bug report for Sorting Hat
* Explain Compass
    * Solely backends of Grimoirelab are included, but panels are not - only data collection like Perceval is there. They are using data analysis including the raw data level analysis and enriched data analysis so they choose grimoirelab-elk. They already contributed the gitee solution to the grimoirelab to Chaoss so theres still some ongoing work which will stay on this organization as downstream of the CHAOSS solution. After verification they will upload it to the CHAOSS griomirelab modules.
    * The 3 modules for the COMPASS SOLUTION is 
1. compass-metrics-model: (find out relation to https://github.com/grimoirelab-gitee/metrics_model) - metrics model that I am working on will go here. They have 3 models already and are going to refactor the structure. There are several classes under that model (metrics_model.py) they will divide it into ecosystem POV. They will keep `MetricsModel` as parent class and abstract the other 3 models. Within the next 2 weeks they should do that. Under `utils.py` what do they have? Utils has some purpose to set up the modules but the main focus is to calculate the final score of each metrics models. You can see that each metrics models should have a final score. One of such is code quality guarantee. One important part is CLEAR descriptions of the metrics within the metrics model. He is able to compare 2 communities with this model on the same graph. For each week, they calculate once. Maybe I will organize into metrics mroe clearly. 
2. compass-service-scheduler: Used to schedule the different modules existing in the SaaS platform. Schedule how to communicate between backend and frontend. 
3. compass-web-service: So far we haven't updated the front end because it's still under development. They are still discussing frontend designing. 

Structure: grimoirelab hosted by server. We have a frontend, frontend score will be replaced by gitee index .

All 3 will be contributed to chaoss once the service is launched towards the end of the year. Various companies teams are working on these solutions. Backend is focusing on gitee and they will cover github datasources once Compass is launched. They will support 2 code hosting platforms maybe in the future, gitlab but they are not focusing on that now. 


## 9/2
Attendees: Yehui, Mabel
* Show work done this week
* Discuss separating "repo" from "project"
* Potential for adding attendee relationships - but this is not necessarily required as when these attendees make contributions they will be covered by another event type.
* Write guidelines for how to use the config file - suggested D1/D2 event types, for example
* Testing possibilities: json premade dataset for some tests, other tests which can be run on regular Grimoirelab indexes in another file (test-driven development is not required for projects like this and won't necessarily be the best approach either)
* Next meeting 9/6 - prepare everything for GSOC final submission (this meeting ended up being skipped due to holidays)

## 9/23
tbd - Agenda: Go over new features added, Timelion visualization, review current state of CHAOSS Compass.