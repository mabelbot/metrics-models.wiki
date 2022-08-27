## 8/19
* Show effect of a 6 month lag time on the final visualization
* We already have a name for it, Chaoss Compass https://github.com/open-metrics-code/compass-metrics-model
* We are going to make it public by end of this year around november
* In that time I think it would be good to involve your MM into the service
* Before we do this, we are working in this organization called open-metrics-code


## 8/26
* Show work done this week
* File Bug report for Sorting Hat
* Explain Compass
    * Solely backends of Grimoirelab are included, but panels are not - only data collection like Perceval is there. They are using data analysis including the raw data level analysis and enriched data analysis so they choose grimoirelab-elk. They already contributed the gitee solution to the grimoirelab to Chaoss so theres still some ongoing work which will stay on this organization as downstream of the CHAOSS solution. After verification they will upload it to the CHAOSS griomirelab modules.
    * The 3 modules for the COMPASS SOLUTION is 
1. compass-metrics-model (find out relation to https://github.com/grimoirelab-gitee/metrics_model)
2. compass-service-scheduler
3. compass-web-service

All 3 will be contributed to chaoss once the service is launched towards the end of the year. Various companies teams are working on these solutions. Backend is focusing on gitee and they will cover github datasources once Compass is launched. They will support 2 code hosting platforms maybe in the future, gitlab but they are not focusing on that now. 