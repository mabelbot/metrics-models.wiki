## 8/19
Attendees: Yehui, Mabel
* Show effect of a 6 month lag time on the final visualization
* We already have a name for it, Chaoss Compass https://github.com/open-metrics-code/compass-metrics-model
* We are going to make it public by end of this year around november
* In that time I think it would be good to involve your MM into the service
* Before we do this, we are working in this organization called open-metrics-code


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