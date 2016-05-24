#Azure Application Insights Notes

Getting Started: https://azure.microsoft.com/en-us/documentation/articles/app-insights-api-custom-events-metrics/  

* App Insights Service Status: http://blogs.msdn.com/b/applicationinsights-status/ 
* Azure Updates (Including App Insights): http://azure.microsoft.com/en-us/updates/ 
* Azure Blog: http://azure.microsoft.com/blog/ 
** Azure Blog (Application-Insights Tag) https://azure.microsoft.com/en-us/blog/tag/application-insights/  


Some useful tips on managing environments and programmatically setting instrumentation keys | https://blogs.msdn.microsoft.com/visualstudioalm/2015/01/07/application-insights-support-for-multiple-environments-stamps-and-app-versions/   

Multiple instrumentation keys for javascript | https://social.msdn.microsoft.com/Forums/vstudio/en-US/510ab4b7-717f-4125-abea-25797139b435/how-do-i-use-two-ai-instrumentation-keys-for-clientside-tracking-on-the-same-page?forum=ApplicationInsights   

Performance Counters | https://blogs.msdn.microsoft.com/visualstudioalm/2015/04/01/application-insights-choose-your-own-performance-counters/  



https://azure.microsoft.com/en-us/documentation/articles/app-insights-api-custom-events-metrics/#limits   

## Application Insights Limits  
There are some limits on the number of metrics and events per application (that is, per instrumentation key).

A maximum rate per second which applies separately to each instrumentation key. Above the limit, some data will be dropped.

    Up to 500 data points per second for TrackTrace calls and captured log data. (100 per second for the free pricing tier.)

    Up to 50 data points per second for exceptions, captured either by our modules or by TrackException calls.

    Up to 500 data points per second for all other data, including both the standard telemetry sent by the SDK modules, and custom events, metrics and other telemetry sent by your code. (100 per second for the free pricing tier.)

Monthly total volume of data, depending on your pricing tier.

Maximum of 200 unique metric names and 200 unique property names for your application. Metrics include data send via TrackMetric as well as measurements on other data types such as Events. Metrics and property names are global per instrumentation key, not scoped to data type.

Properties can be used for filtering and group-by only while they have less than 100 unique values for each property. After the unique values exceed 100, the property can still be used for search and filtering but no longer for filters.

Standard properties such as Request Name and Page URL are limited to 1000 unique values per week. After 1000 unique values, additional values are marked as "Other values". The original value can still be used for full text search and filtering.
