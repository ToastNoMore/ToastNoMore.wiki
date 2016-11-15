![Application Insights Overview](https://github.com/Toastbuster/Toastbuster/blob/master/Azure/images/ApplicationInsightsOverview.png?raw=true)

Getting Started: https://azure.microsoft.com/en-us/documentation/articles/app-insights-api-custom-events-metrics/  

* App Insights Service Status: http://blogs.msdn.com/b/applicationinsights-status/ 
* Azure Updates (Including App Insights): http://azure.microsoft.com/en-us/updates/ 
* Azure Blog: http://azure.microsoft.com/blog/ 
** Azure Blog (Application-Insights Tag) https://azure.microsoft.com/en-us/blog/tag/application-insights/  


Some useful tips on managing environments and programmatically setting instrumentation keys | https://blogs.msdn.microsoft.com/visualstudioalm/2015/01/07/application-insights-support-for-multiple-environments-stamps-and-app-versions/   

Multiple instrumentation keys for javascript | https://social.msdn.microsoft.com/Forums/vstudio/en-US/510ab4b7-717f-4125-abea-25797139b435/how-do-i-use-two-ai-instrumentation-keys-for-clientside-tracking-on-the-same-page?forum=ApplicationInsights   

Performance Counters | https://blogs.msdn.microsoft.com/visualstudioalm/2015/04/01/application-insights-choose-your-own-performance-counters/  

## Application Insights Limits  
https://azure.microsoft.com/en-us/documentation/articles/app-insights-api-custom-events-metrics/#limits   

There are some limits on the number of metrics and events per application (that is, per instrumentation key).

A maximum rate per second which applies separately to each instrumentation key. Above the limit, some data will be dropped.

    Up to 500 data points per second for TrackTrace calls and captured log data. (100 per second for the free pricing tier.)

    Up to 50 data points per second for exceptions, captured either by our modules or by TrackException calls.

    Up to 500 data points per second for all other data, including both the standard telemetry sent by the SDK modules, and custom events, metrics and other telemetry sent by your code. (100 per second for the free pricing tier.)

Monthly total volume of data, depending on your pricing tier.

Maximum of 200 unique metric names and 200 unique property names for your application. Metrics include data send via TrackMetric as well as measurements on other data types such as Events. Metrics and property names are global per instrumentation key, not scoped to data type.

Properties can be used for filtering and group-by only while they have less than 100 unique values for each property. After the unique values exceed 100, the property can still be used for search and filtering but no longer for filters.

Standard properties such as Request Name and Page URL are limited to 1000 unique values per week. After 1000 unique values, additional values are marked as "Other values". The original value can still be used for full text search and filtering.


## Application Insights Using Performance Counters example
ApplicationInsights.config

```xml

<?xml version="1.0" encoding="utf-8"?>
<ApplicationInsights xmlns="http://schemas.microsoft.com/ApplicationInsights/2013/Settings">
  <TelemetryModules>
    <Add Type="Microsoft.ApplicationInsights.DependencyCollector.DependencyTrackingTelemetryModule, Microsoft.AI.DependencyCollector" />
    <Add Type="Microsoft.ApplicationInsights.Extensibility.PerfCounterCollector.PerformanceCollectorModule, Microsoft.AI.PerfCounterCollector">
	<Counters>
        <Add PerformanceCounter="\Process(??APP_WIN32_PROC??)\Handle Count" ReportAs="Process handle count" />
		<Add PerformanceCounter="\.NET CLR Exceptions(??APP_CLR_PROC??)\# of Finallys / Sec" ReportAs=".NET CLR Finallys / sec" />
		<Add PerformanceCounter="\.NET CLR Memory(??APP_CLR_PROC??)\# Bytes in all Heaps" ReportAs=".NET Bytes in all Heaps" />
		<Add PerformanceCounter="\.NET CLR Memory(??APP_CLR_PROC??)\# Induced GC" ReportAs=".NET induced GC" />
		<Add PerformanceCounter="\.NET CLR Memory(??APP_CLR_PROC??)\% Time in GC" ReportAs=".NET % time in GC" />
		<Add PerformanceCounter="\.NET CLR Memory(??APP_CLR_PROC??)\# GC Handles" ReportAs=".NET # GC Handles" />
		<Add PerformanceCounter="\ASP.NET Applications(??APP_W3SVC_PROC??)\Requests/Sec" ReportAs="WWWP Requests/Sec" />
		<Add PerformanceCounter="\ASP.NET Applications(??APP_W3SVC_PROC??)\Errors Total/Sec" ReportAs="WWWP Errors Total/Sec" />
		<Add PerformanceCounter="\ASP.NET Applications(??APP_W3SVC_PROC??)\Requests Timed Out" ReportAs="WWWP Requests Timed Out" />

      </Counters>
      <!--
      Use the following syntax here to collect additional performance counters:
      
      <Counters>
        <Add PerformanceCounter="\Process(??APP_WIN32_PROC??)\Handle Count" ReportAs="Process handle count" />
        ...
      </Counters>
      
      PerformanceCounter must be either \CategoryName(InstanceName)\CounterName or \CategoryName\CounterName
      
      Counter names may only contain letters, round brackets, forward slashes, hyphens, underscores, spaces and dots.
      You may provide an optional ReportAs attribute which will be used as the metric name when reporting counter data.
      For the purposes of reporting, metric names will be sanitized by removing all invalid characters from the resulting metric name.
      
      NOTE: performance counters configuration will be lost upon NuGet upgrade.
      
      The following placeholders are supported as InstanceName:
        ??APP_WIN32_PROC?? - instance name of the application process  for Win32 counters.
        ??APP_W3SVC_PROC?? - instance name of the application IIS worker process for IIS/ASP.NET counters.
        ??APP_CLR_PROC?? - instance name of the application CLR process for .NET counters.
      -->
    </Add>
    <Add Type="Microsoft.ApplicationInsights.Extensibility.Implementation.Tracing.DiagnosticsTelemetryModule, Microsoft.ApplicationInsights" />
    <Add Type="Microsoft.ApplicationInsights.WindowsServer.DeveloperModeWithDebuggerAttachedTelemetryModule, Microsoft.AI.WindowsServer" />
    <Add Type="Microsoft.ApplicationInsights.Web.RequestTrackingTelemetryModule, Microsoft.AI.Web" />
    <Add Type="Microsoft.ApplicationInsights.Web.ExceptionTrackingTelemetryModule, Microsoft.AI.Web" />
  </TelemetryModules>
  <TelemetryChannel Type="Microsoft.ApplicationInsights.WindowsServer.TelemetryChannel.ServerTelemetryChannel, Microsoft.AI.ServerTelemetryChannel" />
  <TelemetryInitializers>
    <Add Type="Microsoft.ApplicationInsights.WindowsServer.AzureRoleEnvironmentTelemetryInitializer, Microsoft.AI.WindowsServer" />
    <Add Type="Microsoft.ApplicationInsights.WindowsServer.DomainNameRoleInstanceTelemetryInitializer, Microsoft.AI.WindowsServer" />
    <Add Type="Microsoft.ApplicationInsights.WindowsServer.BuildInfoConfigComponentVersionTelemetryInitializer, Microsoft.AI.WindowsServer" />
    <Add Type="Microsoft.ApplicationInsights.WindowsServer.DeviceTelemetryInitializer, Microsoft.AI.WindowsServer" />
    <Add Type="Microsoft.ApplicationInsights.Web.SyntheticTelemetryInitializer, Microsoft.AI.Web" />
    <Add Type="Microsoft.ApplicationInsights.Web.ClientIpHeaderTelemetryInitializer, Microsoft.AI.Web" />
    <Add Type="Microsoft.ApplicationInsights.Web.UserAgentTelemetryInitializer, Microsoft.AI.Web" />
    <Add Type="Microsoft.ApplicationInsights.Web.OperationNameTelemetryInitializer, Microsoft.AI.Web" />
    <Add Type="Microsoft.ApplicationInsights.Web.OperationIdTelemetryInitializer, Microsoft.AI.Web" />
    <Add Type="Microsoft.ApplicationInsights.Web.UserTelemetryInitializer, Microsoft.AI.Web" />
    <Add Type="Microsoft.ApplicationInsights.Web.SessionTelemetryInitializer, Microsoft.AI.Web" />
  </TelemetryInitializers>
  <!-- 
    Learn more about Application Insights configuration with ApplicationInsights.config here: 
    http://go.microsoft.com/fwlink/?LinkID=513840
    
    Note: If not present, please add <InstrumentationKey>Your Key</InstrumentationKey> to the top of this file.
  -->
  <!-- 
    Learn more about Application Insights configuration with ApplicationInsights.config here: 
    http://go.microsoft.com/fwlink/?LinkID=513840
    
    Note: If not present, please add <InstrumentationKey>Your Key</InstrumentationKey> to the top of this file.
  -->
  <InstrumentationKey></InstrumentationKey>
  <ResourceID></ResourceID>
  <StatusMonitor>1.3.0-build00446</StatusMonitor>
  <ApplicationInsights>1.2.3</ApplicationInsights>
</ApplicationInsights>
``` 