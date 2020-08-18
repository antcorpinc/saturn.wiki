  using Amazon.KinesisFirehose;
using Cosmos.Logging.Service.Formatters;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.Configuration;
using Serilog;
using Serilog.Core;
using Serilog.Enrichers.AspnetcoreHttpcontext;
using Serilog.Events;
using Serilog.Filters;
using Serilog.Formatting.Json;
using Serilog.Sinks.Amazon.Kinesis.Common;
using Serilog.Sinks.Amazon.Kinesis.Firehose;
using System;
using System.Collections.Generic;
using System.Reflection;
using System.Text;

namespace Cosmos.Logging.Service
{
    public static class SerilogHelper
    {
        public static void WithConfiguration(this LoggerConfiguration loggerConfig,
        string applicationName, IConfiguration config, IServiceProvider provider = null)
        {
            try
            {
                var name = Assembly.GetEntryAssembly()?.GetName();
                var fireHoseclient = new AmazonKinesisFirehoseClient();
                EnrichWithAspNetContext(loggerConfig, provider)
                    .Enrich.FromLogContext()
                    .Enrich.WithMachineName()
                    .Enrich.WithProperty("Assembly", $"{name?.Name}")
                    .Enrich.WithProperty("Version", $"{name?.Version}")
                    .Enrich.WithProperty("Service", applicationName)
                    .ReadFrom.Configuration(config)
                    // Info: Configure File Sink
                    .ConfigureIf(EnableSink(config["Logging:EnableFileSink"]), writeTo => writeTo.Logger((lc) =>
                                    ApplyExcludeFilters(lc, config)
                                    .WriteTo.File(new JsonFormatter(),
                                    $@"./logs/{applicationName}.json")))

                    .ConfigureIf(EnableSink(config["Logging:EnableFileSink"]), writeTo => writeTo.Logger((lc) =>
                                     ApplyFiltersWithLogLevels(lc, config)
                                    .WriteTo.File(new JsonFormatter(),
                                    $@"./logs/{applicationName}_.json", shared: true)))
                    // ~ Info: Configure File Sink
                    // Info: Configure Console Sink
                    .ConfigureIf(EnableSink(config["Logging:EnableConsoleSink"]), writeTo => writeTo.Logger((lc) =>
                                    ApplyExcludeFilters(lc, config)
                                    .WriteTo.Console(new JsonFormatter())))
                    .ConfigureIf(EnableSink(config["Logging:EnableConsoleSink"]), writeTo => writeTo.Logger((lc) =>
                                     ApplyFiltersWithLogLevels(lc, config)
                                    .WriteTo.Console(new JsonFormatter())))
                     // ~ Info: Configure Console Sink
                     // Info: Configure Kinesis Sink
                     .ConfigureIf(EnableSink(config["Logging:EnableKinesisSink"]), writeTo => writeTo.Logger((lc) =>
                             ApplyExcludeFilters(lc, config)
                             .WriteTo.AmazonKinesisFirehose(
                                kinesisFirehoseClient: fireHoseclient,
                                streamName: config["Logging:CosmosAppLogsKinesisStream"],
                                period: TimeSpan.FromSeconds(2),
                                onLogSendError: OnLogSendError,
                                customFormatter: new CustomElasticsearchJsonFormatter(inlineFields: true, renderMessageTemplate: false)
                            )))
                     .ConfigureIf(EnableSink(config["Logging:EnableKinesisSink"]), writeTo => writeTo.Logger((lc) =>
                             ApplyFiltersWithLogLevels(lc, config)
                             .WriteTo.AmazonKinesisFirehose(
                            kinesisFirehoseClient: fireHoseclient,
                           streamName: config["Logging:CosmosAppLogsKinesisStream"],
                           period: TimeSpan.FromSeconds(2),
                           onLogSendError: OnLogSendError,
                           customFormatter: new CustomElasticsearchJsonFormatter(inlineFields: true, renderMessageTemplate: false)
                            )));
                // ~ Info: Configure Kinesis Sink
            }
            catch (Exception ex)
            {
                Console.WriteLine("Exception: Could Not Log due to : {0}", ex.Message);
            }
        }
        private static LoggerConfiguration EnrichWithAspNetContext(LoggerConfiguration loggerConfig,
            IServiceProvider provider)
        {
            if (provider == null)
            {
                return loggerConfig;
            }
            else
            {
                return loggerConfig.Enrich.WithAspnetcoreHttpcontext(provider, GetContextInfo);
            }
        }
        private static bool EnableSink(string enableSink)
        {
            bool result = false;
            if (!String.IsNullOrEmpty(enableSink))
            {
                if (enableSink.Equals("true", StringComparison.OrdinalIgnoreCase))
                {
                    result = true;
                }
            }
            return result;
        }
        private static ContextInformation GetContextInfo(IHttpContextAccessor arg)
        {
            var ctx = arg.HttpContext;
            if (ctx == null) return null;
            var xid = ctx.Request?.Headers["X-Amzn-Trace-Id"];

            if (String.IsNullOrEmpty(xid)) return null;
            var traceInfo = ParseXRayTraceId(xid);
            var ctxInfo = new ContextInformation()
            {
                XRayTraceId = traceInfo
            };
            return ctxInfo;
        }
        private static LoggerConfiguration ApplyFiltersWithLogLevels(LoggerConfiguration lc, IConfiguration config)
        {
            var key = config["Logging:FilterByOnly:Key"]; // Must be part of logEntry
            var value = config["Logging:FilterByOnly:Value"];
            var logMinimumLevel = config["Logging:FilterByOnly:MinimumLevel"];
            LogEventLevel logLevel;
            if (Enum.TryParse(logMinimumLevel, out logLevel) && !String.IsNullOrEmpty(key) && !String.IsNullOrEmpty(value) && !String.IsNullOrEmpty(logMinimumLevel))
            {                
                return lc.MinimumLevel.ControlledBy(new LoggingLevelSwitch(logLevel)).Filter.ByIncludingOnly(Matching.WithProperty<string>(key, k => k == value));
            }
            else
                return lc;
        }
        private static LoggerConfiguration ApplyExcludeFilters(LoggerConfiguration lc, IConfiguration config)
        {
            var key = config["Logging:FilterByOnly:Key"]; // Must be part of logEntry
            var value = config["Logging:FilterByOnly:Value"];
            if (!String.IsNullOrEmpty(key) && !String.IsNullOrEmpty(value))
            {
                return lc.Filter.ByExcluding(Matching.WithProperty<string>(key, k => k == value));
            }
            else
                return lc;
        }
        private static void OnLogSendError(object sender, LogSendErrorEventArgs logSendErrorEventArgs)
        {
            Console.WriteLine("Error: {0}", logSendErrorEventArgs.Message);
        }
        private static string ParseXRayTraceId(string XrayTrace)
        {
            string xRaytraceId = String.Empty;
            string[] stringArray = XrayTrace.Split(';');
            if (stringArray.Length > 0)
            {
                xRaytraceId = stringArray[0].Split('=')[1];
            }
            return xRaytraceId;
        }
    }
}


How to get the RGB in hex of an image
https://imagecolorpicker.com/en/
Generating material palette for colors 
https://blog.bogdancarpean.com/create-custom-color-theme-on-angular-material/
http://mcg.mbitson.com/#!?mcgpalette0=%233f51b5
TypeScript tutorial
https://fettblog.eu/advanced-typescript-guide/
Using serilog in lambda function
https://www.youtube.com/watch?v=UfPGdYbtDTg&t=1278s 
time 22:50
In console 
http://johnlabtest.blogspot.com/2019/03/net-core-console-app-using-serilog-to.html

Performance in Angular Apps
https://www.youtube.com/watch?time_continue=6&v=xT6vKn7ePhc&feature=emb_logo

angular internationalization
https://phrase.com/blog/posts/angular-9-tutorial-on-i18n/
Jet Brains .Net courses
https://pages.jetbrains.com/dotnet-days-2020/twitter
.Net core with aws workshop
https://dotnet-app-modernization.workshop.aws/
Building a Video Chat App with ASP.NET Core 3.1, Angular 9, and Twilio
https://www.twilio.com/blog/video-chat-app-asp-net-core-3-1-angular-9-twilio
Azure static web apps - John Papa
https://johnpapa.net/static-web-apps-first-look/
118n
Angular Vienna, I18N and translations using Angular's dependency injection, January 2020
https://www.youtube.com/watch?v=2pntJ0yzV1Y
https://github.com/vmasek/angular-typed-translations-demo
https://medium.com/angular-in-depth/angular-typed-translations-29353f0a60bc
Use this alternative to i18n , localization in angular
https://github.com/ngneat/transloco
image library in .net 
https://www.nuget.org/packages/SixLabors.ImageSharp/1.0.0-rc0002
Serilog to kenesis 
https://github.com/serilog/serilog-sinks-amazonkinesis/blob/master/sample/AmazonKinesisSample/Program.cs
Angular useful links - DAn Wahlin
https://flipboard.com/@dwahlin/the-angular-magazine-f66o0fd8z?from=share
Serilog to Aws Elastic Search
https://medium.com/emrekizildas/centralized-logging-in-net-core-using-aws-elasticsearch-service-fe3de843085e
Angular 2020
https://damienbod.com/2020/05/13/getting-started-with-angular-development-2020/
BOts and .net core
https://channel9.msdn.com/Shows/On-NET/BBQ-Bots-and-NET-Core?WT.mc_id=channel9-twitter-cda
SEO best practices and requirements for modern sites 
https://www.youtube.com/watch?v=JlP5rBynK3E
https://www.youtube.com/watch?v=oXt-d2qG2po
https://blog.nrwl.io/be-one-with-the-crawler-pt-1-40734d95d4af
Change tracker in Entity Framework
https://channel9.msdn.com/Shows/Visual-Studio-Toolbox/Entity-Framework-Core-Part-2
Adding alternate angular theme
https://medium.com/wineofbits/how-to-change-angular-material-theme-in-just-5-minutes-d8719d1f026
BBC graphs and charts color reference
https://bbc.github.io/rcookbook/#how_to_create_bbc_style_graphics
How to pass list of values as Sql Param with FromSql in Entity framework core
https://stackoverflow.com/questions/61076208/how-to-pass-list-of-values-as-sql-param-with-fromsql-in-entity-framework-core

5 ways to set the URLs for an ASP.NET Core app
https://andrewlock.net/5-ways-to-set-the-urls-for-an-aspnetcore-app/
Check Certificate Expiry Date in .NET Core
https://www.stevefenton.co.uk/2020/04/check-certificate-expiry-date-in-net-core/?utm_source=twitter&utm_medium=feed&utm_campaign=blog
Azure Sql Tutorial
https://docs.microsoft.com/en-in/learn/modules/provision-azure-sql-db/3-create-your-database
Html To pdf generator in .net core
The below by scott allen uses azure functions sample
https://odetocode.com/blogs/scott/archive/2018/02/14/pdf-generation-in-azure-functions-v2.aspx
https://github.com/rdvojmoc/DinkToPdf
https://fizzylogic.nl/2017/08/03/how-to-generate-pdf-documents-in-asp-net-core/
Also can use the library Select.HtmlToPdf.NetCore
The above community free version will print upto 5 pages max.
Sample - It can also send back bytes but the below sample is saving to file on disk
 HtmlToPdf converter = new HtmlToPdf();
        <!--    PdfDocument doc = converter.ConvertHtmlString("<h1>Roni<h1>") -->
           <!-- doc.Save(@"C:\Test\html\html.pdf") -->
       <!--     doc.Close()  -->
Identity specification set to false - Used when you want to turn off identity for integer columns
https://stackoverflow.com/questions/14829911/identity-specification-set-to-false
angular forms
https://medium.com/@tomastrajan/angular-reactive-sub-forms-type-safe-without-duplication-dbd24225e1e8
Json in Entity Framework and Sql
https://github.com/microsoft/sql-server-samples/blob/master/samples/features/json/Entity-Framework/sql-scripts/setup.sql
https://github.com/microsoft/sql-server-samples/blob/master/samples/features/json/Entity-Framework/Models/Models.cs
Css ***
https://pod.link/thecsspodcast
images with mat select
https://stackoverflow.com/questions/49365847/angular-material-put-image-on-selected-value-of-mat-select
Also some samples - PS Ref Ajden Towfeek angular material
 <mat-form-field>
      <mat-select placeholder="Avatar" [(ngModel)]="user.avatar">
        <mat-select-trigger>
          <mat-icon svgIcon="{{user.avatar}}"></mat-icon> {{ user.avatar }}
        </mat-select-trigger>
        <mat-option *ngFor="let avatar of avatars" [value]="avatar">
          <mat-icon svgIcon="{{avatar}}"></mat-icon> {{ avatar }}
        </mat-option>
      </mat-select>
    </mat-form-field>
// Replace the ngModel with FormControlName with initial selected value
Similarly another sample
<mat-form-field>
  <mat-label>Favorite food</mat-label>
  <mat-select  [(value)]="selectedFood">
     <mat-select-trigger>
         <mat-icon>add</mat-icon>  {{selectedFood}}
        </mat-select-trigger>
    <mat-option *ngFor="let food of foods" [value]="food.value">
      <mat-icon>add</mat-icon>{{food.viewValue}}
    </mat-option>
  </mat-select>
</mat-form-field>

Angular interview questions
https://medium.com/@sourabhhsethii/angular-interview-questions-6df8ab17f357
Show/Hide elements in angular
https://stackoverflow.com/questions/45281776/visibilityhidden-in-angular-2/45286163
Displaying Template Data in UI
Use the pretag
https://www.w3schools.com/tags/tag_pre.asp . 
Upcoming SameSite Cookie Changes in ASP.NET and ASP.NET Core - issues with chrome 80 and above
Also note all sites needs to run on https
https://devblogs.microsoft.com/aspnet/upcoming-samesite-cookie-changes-in-asp-net-and-asp-net-core/
https://www.thinktecture.com/en/identity/samesite/prepare-your-identityserver/
Creating a custom ErrorHandlerMiddleware function
https://andrewlock.net/creating-a-custom-error-handler-middleware-function/
Avoiding Microservice Megadisasters - Jimmy Bogard
https://www.youtube.com/watch?v=gfh-VCTwMw8&feature=youtu.be
angular route changes to scroll to the top
RouterModule.forRoot(routes, {scrollPositionRestoration:'enabled'})
https://angular.io/api/router/ExtraOptions#scrollPositionRestoration
angular performance
https://www.youtube.com/watch?v=Tlmx1PbP8Qw
angular tips
https://www.youtube.com/watch?v=2ZFgcTOcnUg
Angular scaleability
https://github.com/duluca/lemon-mart
https://www.youtube.com/watch?v=j5NQ19DGBxM
Lazy loading modules by angular  cli
https://angular.io/guide/lazy-loading-ngmodules
Angular 9 improvements
https://auth0.com/blog/angular-9-whats-new/#L7---The-Legendary-Journey-of-Entry-Components
CREATE CERTIFICATES FOR IDENTITYSERVER4 SIGNING USING .NET CORE
https://damienbod.com/2020/02/10/create-certificates-for-identityserver4-signing-using-net-core/
Practical Asp.Net Core samples
https://www.hanselman.com/blog/HundredsOfPracticalASPNETCoreSamplesToLearnTheFundamentals.aspx
Clean Architecture with ASP.NET Core 3.0 - Jason Taylor - NDC Sydney 2019
https://www.youtube.com/watch?v=5OtUm1BLmG0&t=1966s
https://jasontaylor.dev/
Angular and CSS Grid: Get ready to fall in love | Bill Odom
https://www.youtube.com/watch?v=lh6n0JxXD_g
and the code is at
https://github.com/wnodom/css-grid-playground
https://github.com/wnodom/spacewalk
Excluding health check endpoints from Serilog request logging
https://andrewlock.net/using-serilog-aspnetcore-in-asp-net-core-3-excluding-health-check-endpoints-from-serilog-request-logging/
Color picking
https://material.io/design/color/the-color-system.html#tools-for-picking-colors
Publishing to Nuget Library
https://www.youtube.com/watch?v=bCoVexnomuk
Building Microservices with gRPC and .NET
https://www.youtube.com/watch?v=4anDV0zBIZw
EF Core 3.1 breaks left join with no navigation property
https://blog.johnnyreilly.com/2020/01/ef-core-31-breaks-left-join-with-no-navigation-property.html
My Desktop Setup
https://www.centinosystems.com/blog/community/my-desktop-setup/
Angular animations
https://medium.com/ngconf/animating-angular-route-transitions-ef02b871cc30
Git Clone in Visual Code
Open the Code terminal . Go to the folder where you want the code to be cloned 
Ex. c\github\ronithomas1 and then execute the git clone command as below sample
https://stackoverflow.com/questions/33263491/how-do-i-connect-to-my-existing-git-repo-using-visual-studio-code
Browser Back Button event capture in angular
@HostListener('window:popstate', ['$event'])
  onPopstate(event) {
    alert('pop State - Component');
    console.log(event);
    console.log(JSON.stringify(event.state));
  }
Data Access Migration Toolkit used to migrate from Sql in premise to Azure Sql
https://marketplace.visualstudio.com/items?itemName=ms-databasemigration.data-access-migration-toolkit
Microservices in .net core
https://app.pluralsight.com/player?course=devintersection-azureai-session-28&author=microsoft-azureai&name=3d5eb546-0422-4170-89ee-71cc1df76124&clip=0&mode=live
code -https://github.com/dotnet-architecture/eShopOnContainers
Code for the above
https://github.com/paulyuk/BlazingMicroPizzas
Other references for the above
https://dotnet.microsoft.com/learn/aspnet/microservices-architecture
https://12factor.net/
https://github.com/cncf/trailmap

Publishing Local Nuget Packages
https://docs.microsoft.com/en-us/nuget/quickstart/create-and-publish-a-package-using-visual-studio?tabs=netcore-cli
https://help.github.com/en/github/managing-packages-with-github-packages/configuring-dotnet-cli-for-use-with-github-packages
https://docs.microsoft.com/en-us/nuget/hosting-packages/overview 
Runtime environment configuration with Angular
https://labs.thisdot.co/blog/runtime-environment-configuration-with-angular
Reducing log verbosity with Serilog RequestLogging
https://andrewlock.net/using-serilog-aspnetcore-in-asp-net-core-3-reducing-log-verbosity/
SqlConnection.ConnectionString Property
https://docs.microsoft.com/en-us/dotnet/api/system.data.sqlclient.sqlconnection.connectionstring?view=netframework-4.8&viewFallbackFrom=netcore-3.1
Log Requests and Responses in ASP.NET Core 3
https://elanderson.net/2019/12/log-requests-and-responses-in-asp-net-core-3/
Synchronize multiple SQL Databases with EntityFramework and Linq
https://www.jamoin.de/synchronize-multiple-sql-databases-with-entityframework-and-linq/
creating free svg icons
https://vectr.com/
Angular Material matInput control with thousands separator
https://medium.com/angular-in-depth/angular-material-matinput-control-with-thousands-separation-ebcbb7b027f4
Memory Leaks in asp.net core
https://docs.microsoft.com/en-us/aspnet/core/performance/memory?view=aspnetcore-3.1
Load Balancer in Identity Server 4 with DataProtection
https://github.com/IdentityServer/IdentityServer4/issues/2205
A technique for building high-performance databases with EF Core
https://www.thereformedprogrammer.net/a-technique-for-building-high-performance-databases-with-ef-core/
EF Core power tools 
https://github.com/ErikEJ/EFCorePowerTools
Big Data AI London 2019
https://www.youtube.com/channel/UCFbY6n5Ge7PJ98AtnMcD2eA/videos
Github strong password
https://help.github.com/en/github/authenticating-to-github/creating-a-strong-password
Creating Your Own Build/Test with GitHub Actions
https://www.youtube.com/watch?v=nNw5H31nuU0
How YOU can make your .NET programs more responsive with async/await in .NET Core, C# and VS Code
https://dev.to/dotnet/how-you-can-make-your-net-programs-faster-with-asynchronous-code-in-net-core-c-and-vs-code-471c
Configuring the free TLS/SSL certificates on Azure App Service
https://dev.to/azure/configuring-the-free-tls-ssl-certificates-on-azure-app-service-j2a?__s=wdgebohyrhv9pxa7bijf
Collect Payments With Angular, Stripe Checkout, and Firebase
https://angularfirebase.com/lessons/collect-payments-with-angular-stripe-checkout-and-firebase/
ConfigureAwait FAQ
https://devblogs.microsoft.com/dotnet/configureawait-faq/
Updating an ASP.NET Core 2.2 Web Site to .NET Core 3.1 LTS
https://www.hanselman.com/blog/UpdatingAnASPNETCore22WebSiteToNETCore31LTS.aspx
angular ngbe2019
https://www.youtube.com/playlist?list=PL9pV_RwZceNg1jtLA2fuE3SNAEApuna0o
Async Await - NDC Oslo
https://codetraveler.io/ndcoslo-asyncawait/
ASp.net core rate limiting for IP and client
https://github.com/stefanprodan/AspNetCoreRateLimit/wiki
UI tips
https://medium.com/refactoring-ui/7-practical-tips-for-cheating-at-design-40c736799886
HttpConnection Pooling in .net core
https://www.stevejgordon.co.uk/httpclient-connection-pooling-in-dotnet-core
Google Maps in angular
https://blog.angularindepth.com/google-maps-is-now-an-angular-component-821ec61d2a0
How to skip some Angular http interceptors in some service?
- create HttpClient factory that will allows us to exclude interceptors from the interceptors chain
https://ng-run.com/edit/BOtpvITkYp9lwxiYyJNG?open=app%2Fapi%2Fhttp-client.factory.ts
IHostingEnvironment vs IHostEnvironment - obsolete types in .NET Core 3.0
Upgrading to ASP.NET Core 3.0 - Part 2
https://andrewlock.net/ihostingenvironment-vs-ihost-environment-obsolete-types-in-net-core-3/
Strategies for Cache-Busting Translation Files in Angular - INternationalization
https://netbasal.com/strategies-for-cache-busting-translation-files-in-angular-86143ee14c3c
Angular Clipboard Service
https://timdeschryver.dev/posts/use-the-new-angular-clipboard-cdk-to-interact-with-the-clipboard
Angular YouTube player
https://stackblitz.com/edit/youtube-player-demo?file=src/app/cdk-clipboard-overview-example.ts
https://github.com/angular/components/blob/master/src/youtube-player/README.md
https://dev.to/phenomnominal/the-new-angular-youtube-player-component-2cn6
NDC sydney 2019
https://www.youtube.com/channel/UCTdw38Cw6jcm0atBPA39a0Q/videos
ASP.NET Core Performance Best Practices
https://docs.microsoft.com/en-us/aspnet/core/performance/performance-best-practices?view=aspnetcore-3.0
EF Core 3.0
https://www.codemag.com/Article/1911062/Entity-Framework-Core-3.0-A-Foundation-for-the-Future
PWA with angular CLI
https://web.dev/creating-pwa-with-angular-cli/
ASync and Subscribe when to use
https://debugmode.net/2019/10/24/when-to-use-the-subscribe-method-or-async-pipe-in-angular/
Asp.net core with multiple angular apps
https://www.infoq.com/articles/Angular-Core-3/
Tool to measure pixels
getpixelsnap.com
Setting up reverse proxy in IIS
https://www.sapho.com/documentation/how-to-configure-microsoft-iis-http-server-as-a-reverse-proxy-for-sapho-server-running-on-apache-tomcat/
https://blogs.msdn.microsoft.com/friis/2016/08/25/setup-iis-with-url-rewrite-as-a-reverse-proxy-for-real-world-apps/
To preserve the POST method for the above add a new condition to preserve POST
https://forums.iis.net/t/1234483.aspx?HTTPS+Post+rewrite+is+being+sent+as+GET+Reverse+Proxy+with+IIS+8+0+URL+Rewrite+2+0+and+ARR+3+0+
Identity Server 4 login issue if login screen kept open for too long(By default more than 15 mins) and user tries to login.this scenario can be tested
by adding the below for testing only in the AddOpenIdConnect options
options.RemoteAuthenticationTimeout = TimeSpan.FromSeconds(15); // By default it is 15 mins-- Do not set in PROD just for testing 
The below is added for handling as mentioned in the above link
options.Events.OnRemoteFailure = RemoteAuthFail;
 private Task RemoteAuthFail(RemoteFailureContext context) {
              context.Response.Redirect("/Home/Index");
               context.HandleResponse();
         //   Console.WriteLine("Inside RemoteAuthFail");
            return Task.CompletedTask;
        }
The testing scenario for above is login to app (hybrid flow app) then log off then on the login screen wait for sometime then login - You will get  in the browser address bar this http://qa.mgadmin.com/signin-oidc and with the 500 error
This page isn’t working . HTTP ERROR 500. The above fix will redirect to auth and it should work.
https://github.com/IdentityServer/IdentityServer4/issues/720
Measuring angular app performance using the Chrome Dev Tools
https://www.youtube.com/watch?v=4RzpYxurU88
Angular Material Samples
https://github.com/tomastrajan/angular-ngrx-material-starter
Media queries in angular material
https://material.angular.io/cdk/layout/overview
D3 and angular
https://www.youtube.com/watch?v=3i8voRuZL70
Code at
https://github.com/Yonet/data-story-slides
https://github.com/swimlane/ngx-charts
Slides
https://yonet.github.io/data-story-slides/#/1
Click on the links at the end of the slides to see more d3 and angular samples
Identity server 4 clock skew -- Issue when the client clock is out of sync , then we are unable to login . In that case we can use the below , although it is not recommended
disable_iat_offset_validation 
https://github.com/damienbod/angular-auth-oidc-client/blob/master/API_DOCUMENTATION.md
PWA  references
https://www.youtube.com/watch?v=k5qeXE73zgA
https://slides.com/mhadaily/things-in-pwa-era#/0/70
https://www.pwawithangular.com/
Code for the book Progressive Web Apps with Angular
https://github.com/Apress/progressive-web-apps-with-Angular
Michael Prentice - Composing Accessible UI's With Angular Material Components
https://www.youtube.com/watch?v=OU6z3IKmyNI
Angular Vienna
https://vimeo.com/grusp
Ml.Net Links
https://channel9.msdn.com/Series/MLNET/
.Net conf 2019 links
https://www.youtube.com/playlist?list=PLReL099Y5nRd04p81Q7p5TtyjCrj9tz1t
Tools for picking colors
https://material.io/design/color/the-color-system.html#tools-for-picking-colors
Request for Desktop -- Used as workaround when responsive is not implemented(Should not be used for responsive websites)
https://stackoverflow.com/questions/11702453/how-does-chromes-request-desktop-site-option-work
Deploying Dockerized .NET Apps Without Being a DevOps Guru
https://blog.docker.com/2019/08/deploy-dockerized-apps-without-being-a-devops-guru/
Get all Navigation Properties
https://www.w3schools.com/jsref/prop_nav_language.asp
Localization and Internationalization
https://www.youtube.com/watch?v=GRHyyjjJeKo
Dynamically get the currentLocale
https://angular.io/guide/i18n#setting-up-the-locale-of-your-app
https://angular.io/api/common/DecimalPipe#description

https://github.com/angular/angular/issues/11400
Microservices Pitfalls
https://itnext.io/microservices-c8b5dbdd58b8
Public Speaking by Scott Hanselman
https://speakinghacks.com/
ML.Net youtube list
https://www.youtube.com/playlist?list=PL1rZQsJPBU2TwElfOzqOsUW1yuxKNA091
Angular Auto Focus
https://www.codementor.io/yomateo/auto-focus-with-angular-7-the-directive-osfcl7rrv
Angular component communication - Deborah Kurata -- View Child module
Angular Window reference
https://juristr.com/blog/2016/09/ng2-get-window-ref/
Progressive Web Apps with Angular
https://github.com/Apress/progressive-web-apps-with-Angular
Choosing a JavaScript Framework
https://www.majidhajian.com/blog/which-one-should-i-choose-angular-2-vue-js-react-js-and-ember-js
5 things to do after angular new - Stephen fluin
https://fluin.io/blog/5-things-to-do-after-ng-new
Managing Key-Value Constants in TypeScript
https://dev.to/angular/managing-key-value-constants-in-typescript-221g
Angular Resolver Service Error Handling
PS -->Angular Routing by Deborah Kurata -->Resolver Error Handling
PS --> Angular Http Communication --Retrieving Data with resolvers
How to test the token expiry method in implicit flow
--> In Auth set the Identity and Access Token lifetime to say 120S
--> Stop the Auth
--> Now when renewal happens it will give error
Identity Server Handling Error implicit flow
https://www.scottbrady91.com/OpenID-Connect/Silent-Refresh-Refreshing-Access-Tokens-when-using-the-Implicit-Flow
https://mderriey.com/2016/08/21/openid-connect-and-js-applications-with-oidc-client-js/

GitHub Pull Request Checklist
https://ardalis.com/github-pull-request-checklist#disqus_thread
Build an Infinite Scroll Component in Angular
https://netbasal.com/build-an-infinite-scroll-component-in-angular-a9c16907a94d
Turn TypeScript objects into CRUD APIs
https://github.com/nestjsx/crud
Angular Vienna, Architecting large angular solutions, May 2019
https://www.youtube.com/watch?v=hozkdCsP2fs
RxJS Operators - Real World Use Cases - AngularMix
https://www.slideshare.net/ladyleet/rxjs-operators-real-world-use-cases-angularmix
Advanced Angular Animations
https://slides.com/eladbezalel/advanced-angular-animations#/
Observables compared to promises
https://angular.io/guide/comparing-observables
Becoming the ASP.NET Architect
https://channel9.msdn.com/Shows/Careers-Behind-the-Code/Becoming-the-ASPNET-Architect-with-David-Fowler
Microservices and more in .NET Core 3.0
https://channel9.msdn.com/Shows/On-NET/Microservices-and-more-in-NET-Core-30?WT.mc_id=ondotnet-twitter-cephilli
Serializing a PascalCase Newtonsoft.Json JObject to camelCase
https://andrewlock.net/serializing-a-pascalcase-newtonsoft-json-jobject-to-camelcase/
DateTime.Now: No, no...
https://dev.to/lbugnion/datetime-now-no-no-1013
Augmenting IPrincipal when using IdentityServer authentication middleware in ASP.NET Core
https://rimdev.io/augmenting-principal-identityserver-net-core/
Rxjs multicast
https://blog.angularindepth.com/rxjs-calling-publish-with-a-selector-3ab48f052a4b
https://blog.angularindepth.com/rxjs-whats-changed-with-sharereplay-65c098843e95
https://blog.angularindepth.com/rxjs-how-to-use-refcount-73a0c6619a4e
https://blog.angularindepth.com/rxjs-understanding-the-publish-and-share-operators-16ea2f446635
Microservices with .NET
https://dotnet.microsoft.com/apps/aspnet/microservices
Angular & RxJS: Detecting Memory Leaks
https://itnext.io/angular-rxjs-detecting-memory-leaks-bdd312a070a0
Strategic Domain-Driven Design: The missing link paving the way to your monorepo-based Angular architecture @NgVikings2019
https://speakerdeck.com/manfredsteyer/strategic-domain-driven-design-the-missing-link-paving-the-way-to-your-monorepo-based-angular-architecture-at-ngvikings2019
https://github.com/manfredsteyer/ddd
Customize #Angular #Material Theme
https://www.nikhilwalvekar.com/ng-mat-theme-generator/
https://github.com/walvekarnikhil/ng-mat-theme-generator
Localization for ASP.Net Core 2.2
https://ngohungphuc.wordpress.com/2019/05/25/localization-for-asp-net-core-2-2/
Angular template syntax highlighting for 
@code
https://marketplace.visualstudio.com/items?itemName=ghaschel.vscode-angular-html

Pass ASP.NET Core Appsettings Values to Angular
https://elanderson.net/2017/10/pass-asp-net-core-appsettings-values-to-angular/
ngAir 205 - Push-Based Architectures with RxJS with Thomas Burleson
https://www.youtube.com/watch?v=HnNytR32Otk
Developing a Dockerized Asp.Net Core Application Using Visual Studio Code
https://medium.com/@waelkdouh/developing-a-dockerized-asp-net-core-application-using-visual-studio-code-6ccfc59d6f6
Most Of Your Modal Windows Should Be Directly Accessible By Route In Angular 7.2.15
https://www.bennadel.com/blog/3620-most-of-your-modal-windows-should-be-directly-accessible-by-route-in-angular-7-2-15.htm?utm_content=bufferfdabf&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer
How Netflix Thinks of DevOps
https://www.youtube.com/watch?v=UTKIT6STSVM&feature=youtu.be
Theming Angular apps with CSS Custom Properties
https://coryrylan.com/blog/theming-angular-apps-with-css-custom-properties
Angular Animations Workshop
https://slides.com/thomasburleson/angular-animations/fullscreen
https://stackblitz.com/edit/ngconf-2109-animations-gsap?embed=1&file=index.ts&hideNavigation=1&view=preview
Push-Based Architectures in angular
https://slides.com/thomasburleson/reactive-angular-rxjs-facades/fullscreen#/
Attaching Authorization Token Headers in Angular
https://www.youtube.com/watch?v=OoIL3JDWCd8
Where to store JWT token in Angular App
https://www.youtube.com/watch?v=tabtTvOKEmA
All the Web talks from Google I/O 2019:
https://www.youtube.com/playlist?list=PLNYkxOF6rcIATmAmz7HcCzongGvQEtx8i
ASPNETCore-Angular-SignalR-Typescript
https://github.com/FabianGosebrink/ASPNETCore-Angular-SignalR-Typescript
Improve your Docker workflow with this VS Code extension
https://dev.to/azure/improve-your-docker-workflow-with-this-vs-code-extension-j60
Exploring Angular Lifecycle Hooks – OnDestroy:
https://ultimatecourses.com/blog/exploring-angular-lifecycle-hooks-ondestroy

UPDATING MICROSOFT ACCOUNT LOGINS IN ASP.NET CORE WITH OPENID CONNECT AND AZURE ACTIVE DIRECTORY
https://damienbod.com/2019/05/17/updating-microsoft-account-logins-in-asp-net-core-with-openid-connect-and-azure-active-directory/
Add HTTPS To Any Site For Free
https://ardalis.com/add-https-to-any-site-for-free
@GoogleFonts now let's you control web font loading using `font-display`. Say hello to the `display` parameter
https://font-display.glitch.me/
The Three Building Blocks of Elite Angular Teams
https://christianlydemann.com/the-three-building-blocks-of-elite-angular-teams/
HANDLING ACCESS TOKENS FOR PRIVATE APIS IN ASP.NET CORE
https://damienbod.com/2019/05/10/handling-access-tokens-for-private-apis-in-asp-net-core/
Securing ASPNET Core Apps and API using identity server 4
https://onedrive.live.com/?authkey=%21AEWl77gZtfI1Xkw&id=1965DB52C0BCA35%212137&cid=01965DB52C0BCA35
RxJS - Advanced Patterns
Operating Heavily Dynamic UIs
https://docs.google.com/presentation/d/1v7asZdpshSk6xUGITvJhpvTnvDjdQT8O3QHsxk0lkM0/edit
https://www.youtube.com/watch?v=XKfhGntZROQ
Accessing DOM elements in Angular Directives — event.target vs ElementRef
https://blog.angularindepth.com/accessing-dom-elements-in-angular-directives-event-target-vs-elementref-9dd606b17840
Working with Angular forms in an enterprise environment
https://blog.angularindepth.com/working-with-angular-forms-in-an-enterprise-environment-8279df4ae6fd
Automatically Detect Expiring HTTPS SSL Certificates
https://ardalis.com/automatically-detect-expiring-https-ssl-certificates
Supercharging ASP.NET Core API with OData
https://devblogs.microsoft.com/odata/supercharging-asp-net-core-api-with-odata/?utm_campaign=ASP.NET%20Weekly&utm_medium=email&utm_source=Revue%20newsletter
How bad is it if I don't unsubscribe from my #RxJS Subscriptions?
https://www.youtube.com/watch?time_continue=268&v=PjHIqx0w4do
ASP.NET DevOps
https://channel9.msdn.com/Tags/asp.net-devops?WT.mc_id=ondotnet-twitter-cephilli
Using .NET and Docker Together – DockerCon 2019 Update
https://devblogs.microsoft.com/dotnet/using-net-and-docker-together-dockercon-2019-update/?WT.mc_id=social-twitter-shboyer
Updated my AlbumViewer #aspnetcore #angular sample to Angular 8 (RC).  No major incident there - the version upgrades are getting easier especially with (link: https://update.angular.io/) update.angular.io.
Also swapped out Cookie authentication for token based auth in this update.
https://github.com/RickStrahl/AlbumViewerVNext
Animating Angular’s *ngIf and *ngFor
https://medium.com/ngconf/animating-angulars-ngif-and-ngfor-32a6ff26ed2d
https://medium.com/ngconf/upgrading-an-existing-angular-application-to-cli-7-3-for-conditional-polyfills-fcc483e453a9
https://medium.com/the-new-control-plane/comparing-the-identity-providers-idps-that-i-use-f57aac756c70
Upgrading an Existing Angular Application to CLI 7.3 for Conditional Polyfills
https://medium.com/ngconf/upgrading-an-existing-angular-application-to-cli-7-3-for-conditional-polyfills-fcc483e453a9
ng add
https://ngadd.com/
Controlling Output Folders and Content
https://weblog.west-wind.com/posts/2019/Apr/30/NET-Core-30-SDK-Projects-Controlling-Output-Folders-and-Content
Getting error on identity server post login ..
First check the date time is correct on users machine
Was able to replicate on home laptop when date time was not correct
Error on console is 
No matching state found in storage at oidc-client.min.js:3
and resolution is
https://github.com/IdentityModel/oidc-client-js/issues/832

Angular Kiev Conference
https://blog.angularindepth.com/videos-from-angular-in-depth-2019-conference-are-available-now-c8554b695cbb
breadcrumb in angular
https://medium.com/@bo.vandersteene/angular-5-breadcrumb-c225fd9df5cf
https://github.com/bovandersteene/ngx-breadcrumb
https://stackblitz.com/edit/angular-s4fvjg?file=src%2Fapp%2Fapp-routing.module.ts
Routing to auxilliary/secondary angular child routes -- Look at the parent in the activated route
https://www.bennadel.com/blog/3351-closing-secondary-router-outlet-views-from-within-the-named-route-view-components-in-angular-4-4-4.htm

Angular Animations
https://www.youtube.com/watch?time_continue=4&v=hdenmlQr2XA
https://slides.com/eladbezalel/advanced-angular-animations#/6/20
ng vikings 2019
https://www.youtube.com/playlist?list=PLVI0Ut22uwY5n8nKfDZeUb14tNksI4ny4
Using .NET and Docker Together – DockerCon 2019 Update
https://devblogs.microsoft.com/dotnet/using-net-and-docker-together-dockercon-2019-update/?WT.mc_id=social-twitter-shboyer
RickStrahl/AlbumViewerVNext -angular 8
https://github.com/RickStrahl/AlbumViewerVNext
Animating Angular’s *ngIf and *ngFor
https://medium.com/ngconf/animating-angulars-ngif-and-ngfor-32a6ff26ed2d
Comparing the Identity Providers (IDP’s) that I use
https://medium.com/the-new-control-plane/comparing-the-identity-providers-idps-that-i-use-f57aac756c70
Upgrading an Existing Angular Application to CLI 7.3 for Conditional Polyfills
https://medium.com/ngconf/upgrading-an-existing-angular-application-to-cli-7-3-for-conditional-polyfills-fcc483e453a9
ng add
https://ngadd.com/
.NET Core 3.0 SDK Projects: Controlling Output Folders and Content
https://weblog.west-wind.com/posts/2019/Apr/30/NET-Core-30-SDK-Projects-Controlling-Output-Folders-and-Content
Stacks vs. Queues In JavaScript
https://dev.to/emmawedekind/stacks-vs-queues-in-javascript-4d1o?utm_source=digest_mailer&utm_medium=email&utm_campaign=digest_email
ASP.NET Core 3.0 Configuration Factsheet
https://www.red-gate.com/simple-talk/dotnet/net-development/asp-net-core-3-0-configuration-factsheet/
Verifying your Database Deployment with Azure DevOps
https://channel9.msdn.com/Shows/DevOps-Lab/Verifying-your-Database-Deployment-with-Azure-DevOps
exploring Angular Lifecycle Hooks – OnDestroy
https://ultimatecourses.com/blog/exploring-angular-lifecycle-hooks-ondestroy
How to Call the Azure REST APIs with Postman In No Time Flat
https://blog.jongallant.com/2019/04/azure-rest-apis-postman-in-no-time-flat/?
.NET application migration using Azure App Services and Azure Container Services
https://azure.microsoft.com/en-us/blog/net-application-migration-using-azure-app-services-and-azure-container-services/?WT.mc_id=social-twitter-shboyer
Thinking in nested streams with RxJS
https://medium.com/@rangleio/thinking-in-nested-streams-with-rxjs-8e7d51ce4775
Sustainable Angular Architectures With Strategic Design And Monorepos
https://www.softwarearchitekt.at/post/2019/03/04/sustainable-angular-architectures-with-strategic-design-and-monorepos-part-2-implementation.aspx
Comprehensive list of built-in utility types in TypeScript
https://codewithstyle.info/Comprehensive-list-of-useful-built-in-types-in-TypeScript/
Compile-time vs. Runtime configuration of your Angular App
https://juristr.com/blog/2018/01/ng-app-runtime-config/#how-does-the-app-initializer-work
Recommended VS Code Extensions for Angular 
https://dev.to/azure/recommended-vs-code-extensions-for-angular-developers-c59?utm_source=t.co&utm_medium=referral
A Deep Dive into Angular's NgOnDestroy
https://wesleygrimes.com/angular/2019/03/29/making-upgrades-to-angular-ngondestroy.html
Demystifying CI and Delivering Web Apps to the Cloud
https://realtalkjavascript.simplecast.fm/2b38e7f2
How to find all objects in a SQL Server Schema
https://ardalis.com/how-to-find-all-objects-in-a-sql-server-schema
Avoid Referencing Infrastructure in Visual Studio Solutions
https://ardalis.com/avoid-referencing-infrastructure-in-visual-studio-solutions
Rxjs Magic
https://slides.com/nataliatepluhina/rxjs-magic#/
Ardalis - Adding Features to an ASP.NET Core App Hosted in Azure (devbetter.com)
https://www.youtube.com/watch?v=NfZUeqF7Ex0
Testing Angular with Cypress.io | Joe Eames | AngularConnect 2018
https://www.youtube.com/watch?v=eZyD-8qglWY
Encrypting Identity Tokens in IdentityServer4
https://www.scottbrady91.com/Identity-Server/Encrypting-Identity-Tokens-in-IdentityServer4
Great example of using (link: http://ASP.NET) ASP.NET Core and Angular by 
@RickStrahl
 https://github.com/RickStrahl/AlbumViewerVNext

Dynamic filtering with RxJs and Angular forms
https://blog.angulartraining.com/dynamic-filtering-with-rxjs-and-angular-forms-a-tutorial-6daa3c44076a
Using strongly-typed entity IDs to avoid primitive obsession (Part 1)
https://andrewlock.net/using-strongly-typed-entity-ids-to-avoid-primitive-obsession-part-1/
Effective Structure Scaffolding With Angular Schematics
https://www.youtube.com/watch?v=yvr9l-tRA0s&t=37s
https://github.com/anfibiacreativa/frontendddevlove-angular-schematics
https://blog.angularindepth.com/effective-automated-scaffolding-with-angular-schematics-c61d6640b7d5
Stripe API with ASP.NET Core - Part 2 Subscription handling
https://ml-software.ch/posts/stripe-api-with-asp-net-core-part-2
Uploading large files with streaming
https://docs.microsoft.com/en-us/aspnet/core/mvc/models/file-uploads?view=aspnetcore-2.2#uploading-large-files-with-streaming
Routing to Angular Material Dialogs
https://medium.com/ngconf/routing-to-angular-material-dialogs-c3fb7231c177
Identity Server - Brock 
https://onedrive.live.com/?authkey=%21ACOF_Kk2-CV98fs&id=1965DB52C0BCA35%212129&cid=01965DB52C0BCA35
Native image lazy-loading for the web
https://addyosmani.com/blog/lazy-loading/
Using the Iterator Pattern in JavaScrip
https://blog.codewithdan.com/using-the-iterator-pattern-in-javascript/
Exploring C# 8
https://www.youtube.com/watch?v=ZtDHRPBU-lc
Front End PWA
https://speakerdeck.com/christianliebel/frontend-der-zukunft-progressive-web-apps-fur-net-entwickler-52418789-d092-4bf2-9e4d-c001b320f31b
https://github.com/thinktecture/ddf-2019-frontend-pwa
OfflinePWA
https://github.com/jschwarty/offlinepwa
Build, Run, & Continuously Deploy Docker Containers to Azure App Service
https://www.youtube.com/watch?v=O5aXcmKc1HU&__s=wdgebohyrhv9pxa7bijf
Visual Studio 2019 Launch: Build amazing web apps with .NET Core
https://www.youtube.com/watch?v=vcjj5pT0bSQ
.NET Core Workers as Windows Services
https://devblogs.microsoft.com/aspnet/net-core-workers-as-windows-services/?utm_source=jeliknes&utm_medium=twitter&utm_campaign=link&WT.mc_id=link-twitter-jeliknes
How I Write Online Articles
https://dev.to/azure/how-i-write-online-articles-1lfb
Microservices Using ASP.NET Core
https://www.c-sharpcorner.com/article/microservice-using-asp-net-core/
Angular — Understanding Angular lifecycle hooks with a Sample Project
https://medium.com/bhargav-bachina-angular-training/angular-understanding-angular-lifecycle-hooks-with-a-sample-project-375a61882478 
Use Your ASP.NET Core App as an Executable
https://odetocode.com/blogs/scott/archive/2019/03/27/net-core-opinion-12-use-your-asp-net-core.aspx
Used @twilio + @Azure
https://docs.microsoft.com/en-us/azure/twilio-dotnet-how-to-use-for-voice-sms?WT.mc_id=twiliodemo-social-chcondon
RxJS Operators - Multicasting Operators - Real World Use Cases
https://www.youtube.com/watch?v=Uw6BTu_RFnY
First docs on the new IdentityServer/SPA templates in http://ASP.NET  Core 3.0
https://docs.microsoft.com/en-us/aspnet/core/security/authentication/identity-api-authorization?view=aspnetcore-3.0
Try Device Flow with IdentityServer4
https://leastprivilege.com/2019/02/08/try-device-flow-with-identityserver4/
Angular Reactive Forms: Tips and Tricks
https://netbasal.com/angular-reactive-forms-tips-and-tricks-bb0c85400b58
Stripe API with ASP.NET Core - Part 1 Setup and Configuration
https://ml-software.ch/posts/stripe-api-with-asp-net-core-part-1
Entity Framework Core: Show Parameter Values in Logging
https://itnext.io/entity-framework-core-show-parameter-values-in-logging-5ac58b6a4929
 SVGs with Angular in this Performance Playground
https://angularperformanceplayground.com/app/graph
The Ease Of Using Higher Order Operators - Michael Hladky| ng-India 2019
https://www.youtube.com/watch?v=My6fBeYRKyA
Creating a not-empty GUID validation attribute and a not-default validation attribute
https://andrewlock.net/creating-an-empty-guid-validation-attribute/
Learn how to conditionally add styles to a DOM element in Angular
https://juristr.com/blog/2016/01/learning-ng2-dynamic-styles/
ASP.NET Core Identity Series – OAuth 2.0, OpenID Connect & IdentityServer
https://chsakell.com/2019/03/11/asp-net-core-identity-series-oauth-2-0-openid-connect-identityserver/
Angular Reactive Forms: Tips and Tricks
https://netbasal.com/angular-reactive-forms-tips-and-tricks-bb0c85400b58
SECURITY EXPERIMENTS WITH GRPC AND ASP.NET CORE 3.0
https://damienbod.com/2019/03/06/security-experiments-with-grpc-and-asp-net-core-3-0/
Real-time web applications with ASP.NET Core SignalR
https://www.youtube.com/watch?v=YwezzKWrFuo&feature=youtu.be
Tips and tricks for ASP.NET Core applications
https://dusted.codes/advanced-tips-and-tricks-for-aspnet-core-applications
Steve GORDON: Docker for .NET Developers @ Update Conference Prague 2018
https://www.youtube.com/watch?v=maF64dFUJzs
Episode 21: Dynamically Generated Forms in Angular with Raul Jimenez
https://realtalkjavascript.simplecast.fm/2eb4cc14
Scope and claims design in IdentityServer
https://brockallen.com/2019/02/25/scope-and-claims-design-in-identityserver/
Getting Started with .NET Core on Linux
https://www.youtube.com/watch?v=G4zztfPZ-1I
Add HTTPS To Any Site For Free
https://ardalis.com/add-https-to-any-site-for-free
Decision table: .NET frameworks to use for Docker
https://docs.microsoft.com/en-us/dotnet/standard/microservices-architecture/net-core-net-framework-containers/container-framework-choice-factors?WT.mc_id=twitter-social-shboyer
Applying the Builder Pattern to Improve an Angular Service
https://ardalis.com/applying-the-builder-pattern-to-improve-an-angular-service
Compile-time vs. Runtime configuration of your Angular App
https://juristr.com/blog/2018/01/ng-app-runtime-config/
A step-by-step guide to integrating a third party widget with Angular
https://blog.angularindepth.com/a-step-by-step-guide-to-integrating-a-third-party-widget-with-angular-99c2fed174a4
Bitmasks: A very esoteric (and impractical) way of managing booleans
https://dev.to/zenmumbler/comment/6e2a
The 7 Best Data Visualization Tools Available Today
https://www.forbes.com/sites/bernardmarr/2017/07/20/the-7-best-data-visualization-tools-in-2017/#61405ee06c30
Fully functional WhatsApp Clone using Angular, GraphQL, Apollo, TypeScript and PostgreSQL
https://medium.com/the-guild/fully-functional-whatsapp-clone-using-angular-graphql-apollo-typescript-and-postgresql-5479d83baaa4
Content Projection with Angular
https://medium.com/disney-streaming/content-projection-with-angular-dbc61c6c181
Using EF Core's InMemory Provider To Store A "Database" In Memory
https://exceptionnotfound.net/ef-core-inmemory-asp-net-core-store-database/
The difference between NgDoCheck and AsyncPipe in OnPush components
https://blog.angularindepth.com/the-difference-between-ngdocheck-and-asyncpipe-in-onpush-components-4918ec4b29d4
Scope and claims design in IdentityServer
https://brockallen.com/2019/02/25/scope-and-claims-design-in-identityserver/
RXJS Subjects - Real World Use Cases - Async Subject, BehaviorSubject, Subject, and ReplaySubject
https://www.youtube.com/watch?v=p6LjHxHvKi0
"What you need to know about http://ASP.NET  Core 2.2" w/ @davidfowl
& @DamianEdwards
https://www.youtube.com/watch?time_continue=446&v=c8AIAEPKM2Q
ASP.NET CORE OAUTH DEVICE FLOW CLIENT WITH IDENTITYSERVER4
https://damienbod.com/2019/02/20/asp-net-core-oauth-device-flow-client-with-identityserver4/
Docker — from the beginning, Part I
https://itnext.io/docker-from-the-beginning-part-i-ae809b84f89f
When Identity Server(STS) and Web are used in Load balancer make sure that the load balancer for Web and STS has sticky
session enabled.
Common Deactivate guard -- Don't use the below as confirm is Js function which does not behave consistently across browser
.And using dialog box which is async doesn't work properly
https://scotch.io/courses/routing-angular-2-applications/candeactivate
https://github.com/scotch-io/angular2-routing-course
Common Deactivate guard - use this
https://medium.com/@tobias.ljungstrom/how-to-use-a-custom-dialogue-with-the-candeactivate-route-guard-in-angular-385616470b6a
Sample implementation for contact.component in B2b
XSRF needed or not
https://odetocode.com/blogs/scott/archive/2017/02/06/anti-forgery-tokens-and-asp-net-core-apis.aspx
https://damienbod.com/2017/05/09/anti-forgery-validation-with-asp-net-core-mvc-and-angular/
Load Balancing in Identity Server
https://leastprivilege.com/2017/10/09/new-in-identityserver4-v2-simplified-configuration-behind-load-balancers-or-reverse-proxies/
sample for above
services.AddIdentityServer(options => options.PublicOrigin = "https://identity.example.com")
https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/proxy-load-balancer?view=aspnetcore-2.2
https://github.com/IdentityServer/IdentityServer4/issues/1299
https://gitter.im/IdentityServer/IdentityServer4/archives/2018/02/19
https://github.com/IdentityServer/IdentityServer4/issues/2466
ndclondon2019
https://www.youtube.com/channel/UCTdw38Cw6jcm0atBPA39a0Q/videos
Development workflow for Docker apps
https://docs.microsoft.com/en-us/dotnet/standard/microservices-architecture/docker-application-development-process/docker-app-development-workflow
The Founder’s Guide to Understanding Investors
https://www.atrium.co/blog/startup-investors/
Automated date based versioning for ASP.NET Core assemblies using Azure DevOps
https://gunnarpeipman.com/aspnet/date-based-versioning/?WT.mc_id=link-twitter-jeliknes
Logging in EF Core 2.2 Has a Simpler Syntax–More like ASP.NET Core
http://thedatafarm.com/data-access/logging-in-ef-core-2-2-has-a-simpler-syntax-more-like-asp-net-core/
Sample code for my "EF Core 2: Getting Started" course released Feb 2018
Julie lerman updated the above to ef core 2.2
https://github.com/julielerman/PluralsightEFCore2GettingStarted
ngVikings 2018
https://confpad.io/#/2018-03-01-ngvikings-2018
Moving your ASP.NET applications to the Microsoft Cloud
https://blogs.msdn.microsoft.com/premier_developer/2019/01/14/moving-your-asp-net-applications-to-the-microsoft-cloud/
Angular: Nested Reactive Forms Using ControlValueAccessors(CVAs)
https://blog.angularindepth.com/angular-nested-reactive-forms-using-cvas-b394ba2e5d0d
Did You Just Screw Up the UI? with Ryan Burgess of Netflix
https://realtalkjavascript.simplecast.fm/ab884884
5 Things I wish I knew about the CDK's Drag & Drop
https://fluin.io/blog/things-I-wish-I-knew-about-CDK-drag-drop
Google Analytics with Tag Manager and Angula
https://fluin.io/blog/google-analytics-with-tag-manager-and-angular
https://developers.google.com/analytics/devguides/collection/gtagjs/migration#track_events
UserId in google analytics
https://support.google.com/analytics/answer/3123666
Privacy policies related to user in google analytics
https://marketingplatform.google.com/about/analytics/terms/us/
PASSING JAVASCRIPT VALUES TO ASP.NET CORE VIEW COMPONENTS
https://damienbod.com/2019/01/24/passing-javascript-values-to-asp-net-core-view-components/
Cheat Sheet: OAuth for Browser-Based Applications (e.g. a JavaScript SPA)
https://www.scottbrady91.com/OAuth/Cheat-Sheet-OAuth-for-Browser-Based-Applications
Clean Architecture ASp.net core
https://www.youtube.com/watch?v=_lwCVE_XgqI&feature=youtu.be
and code for the above
https://github.com/JasonGT/NorthwindTraders
Anguar File Uploader
https://www.npmjs.com/package/ngx-awesome-uploader

JavaScript ES6 LINQ Equivalents
https://ardalis.com/javascript-es6-linq-equivalents
Host ASP.NET Core SignalR in background services
https://docs.microsoft.com/en-us/aspnet/core/signalr/background-services?view=aspnetcore-2.2
Build a Video Chat App with ASP.NET Core, Angular, and Twilio
https://www.twilio.com/blog/video-chat-app-asp-net-core-angular-twilio
Throttling notifications from multiple users with RxJS
https://blog.angularindepth.com/throttling-notifications-from-multiple-users-with-rxjs-4d90473f34aa

What to consider when choosing colors for data visualization
https://blog.datawrapper.de/colors/
Expecting the Unexpected — Best practices for Error handling in Angular
https://blog.angularindepth.com/expecting-the-unexpected-best-practices-for-error-handling-in-angular-21c3662ef9e4
The Best Way To Unsubscribe RxJS Observables In The Angular Applications
https://blog.angularindepth.com/the-best-way-to-unsubscribe-rxjs-observable-in-the-angular-applications-d8f9aa42f6a0
Securing Web Applications and APIs with http://ASP.NET  Core 2.2 and 3.0 (Identity Server)
https://www.youtube.com/watch?v=rh4fn2ZWFvo
Building Clients for OpenID Connect/OAuth 2-based Systems (Identity Server)
https://www.youtube.com/watch?v=-T0arpzOcgw&feature=youtu.be
Display Server Side Validation Errors with Angular
https://juristr.com/blog/2019/02/display-server-side-validation-errors-with-angular/
Key event filtering (with key.enter)
You can filter keyboard events by key name using the syntax: (EventName.KeyName) = "HandlerExpr"
Examples:
🔸 (keydown.control) = "invokeOnCtrlDown()"
🔸 (keyup.esc) = "invokeOnEscUp()"
🔸 (keydown.2) = "invokeOn2Down()"
https://angular.io/guide/user-input#key-event-filtering-with-keyenter

RxJS Advanced Patterns: Operating Heavily Dynamic UI's
https://www.youtube.com/watch?v=ZaUxIX_Q0R4
Debug Angular apps in production without revealing source maps
https://blog.angularindepth.com/debug-angular-apps-in-production-without-revealing-source-maps-ab4a235edd85
Reactive Angular Animations,  Frontend Dev Love
https://docs.google.com/presentation/d/1QxhLZf33XvCEIWvoXAAsdJSWaPHteI0Zb6-PLMmgNh4/edit#slide=id.g4cae059276_0_0
AUTO GENERATED .NET API CLIENTS USING NSWAG AND SWASHBUCKLE SWAGGER
https://damienbod.com/2019/02/13/auto-generated-net-api-clients-using-nswag-and-swashbuckle-swagger/
Try Device Flow with IdentityServer4
https://leastprivilege.com/2019/02/08/try-device-flow-with-identityserver4/
The Ultimate Guide to Asynchronous Programming in C# and http://ASP.NET 
https://exceptionnotfound.net/asynchronous-programming-in-asp-net-csharp-ultimate-guide/
Free Public Api's - Todd Motto
https://github.com/toddmotto/public-apis
AspNetCore-Developer-Roadmap - Tools and Tech
https://github.com/MoienTajik/AspNetCore-Developer-Roadmap
Explore Angular Router's runGuardsAndResolvers
https://juristr.com/blog/2019/01/Explore-Angular-Routers-runGuardsAndResolvers/

Native or PWA? How to Choose the Right Approach for Mobile App Development
https://blog.ionicframework.com/native-or-pwa-how-to-choose-the-right-approach-for-mobile-app-development/?utm_medium=social&utm_campaign=pwa+blog+post&utm_source=Twitter
NDC London 2019
https://speakerdeck.com/davidfowl/scaling-asp-dot-net-core-applications
Angular File Uploader with image cropper
https://www.npmjs.com/package/ngx-awesome-uploader
Sample of adding CroppperOptions for the above
[cropperOptions]="{aspectRatio:'4/3'}"
Context menus in angular
https://netbasal.com/context-menus-made-easy-with-angular-cdk-963797e679fc
Recursive LArge Reactive ng forms
https://www.youtube.com/watch?v=JKxU53CxA-s&index=20&list=PLFMi8sXIcHF_6p2zwttrXmDBU6ZDhPA0F

ngAtlanta
https://www.youtube.com/channel/UCxaWFaZmr4VnHXRAfikUMdA
Projections in Entity Framework
https://benjii.me/2018/01/expression-projection-magic-entity-framework-core/
PWA video
https://angulartraining.teachable.com/courses/376760/lectures/5839078
Migration from ASP.NET Core 2.1 to 2.2
https://itnext.io/migration-from-asp-net-core-2-1-to-2-2-9f16c6995064
Angular best practices
https://malcoded.com/posts/angular-best-of-2018
Deep dive into content projection - Eudes Petonnet
https://www.youtube.com/watch?v=PTwKhxLZ3jI&t=746s
https://stackblitz.com/edit/ng-conf-2018-content-projection
Reactive Forms and async |
https://coryrylan.com/blog/using-angular-forms-with-async-data
angular guards 
https://juristr.com/blog/2018/11/better-route-guard-redirects/
Angular and RxJS by Stephen Fluin
https://www.youtube.com/watch?v=aYurQaN3RoE&t=10s
Virtual Scroll with Angular CDK - Whats new in V7 - stephen fluin
https://www.youtube.com/watch?v=0HZWMCees20&t=3s
Angular Animations
https://coryrylan.com/blog/introduction-to-angular-router-animations
https://www.youtube.com/watch?v=Oh9wj-1p2BM
http://slides.yearofmoo.com/ng-conf-2017-slides/#/0/0/
yom.nu/ng-conf-2017-demo
yom.nu/ng-conf-2017-code
https://github.com/matsko/ng4-animations-preview
angular animations - angular connect 2017
https://www.youtube.com/watch?v=rnTK9meY5us
 and the source code is at 
https://www.yearofmoo.com/2017/06/new-wave-of-animation-features.html
ng vikings ***
https://www.youtube.com/watch?v=cMs5rvc7KqM
ng conf 2018 ***
https://www.youtube.com/watch?v=abqiKjkeaRE&list=PL18cI3TmfldZh-LRbu5Uc-rDvoYlyGLqz
Rxjs Observables -- Ward Bell
https://www.youtube.com/watch?v=q--U25yPTrA&index=31&list=PL18cI3TmfldZh-LRbu5Uc-rDvoYlyGLqz
and the code link is 
https://github.com/SanderElias/rxjs-in-ng-angular_berlin
Identifying Browsers
https://developer.mozilla.org/en-US/docs/Web/API/Window/navigator
Angular Preloading Strategies
https://vsavkin.com/angular-router-preloading-modules-ba3c75e424cb
https://medium.com/@adrianfaciu/custom-preloading-strategy-for-angular-modules-b3b5c873681a
Angular Preloading Strategies - Lazy Loading -Also has info to identify device type + borwser type
https://www.youtube.com/watch?v=cMs5rvc7KqM
https://github.com/chaosmonster/lazy-strategy
https://www.youtube.com/watch?v=JnrZoKHZ7uM

Front end development and change detection
https://www.youtube.com/watch?v=1i8klHov3vA&feature=youtu.be&a=
A Netflix Web Performance Case Study
https://medium.com/dev-channel/a-netflix-web-performance-case-study-c0bcde26a9d9
Angular Animations
https://www.slideshare.net/sulco/animating-angular-applications
EntityFrameworkCore Logging in ASP.NET Core
https://wildermuth.com/2018/11/07/EntityFrameworkCore-Logging-in-ASP-NET-Core
Using Angular Route Guards to Limit Access by Roles
https://www.prestonlamb.com/blog/using-angular-route-guards-to-limit-access-by-roles
Parsing in C#
https://vimeo.com/album/5474847/video/299411016
Building C# 8.0
https://blogs.msdn.microsoft.com/dotnet/2018/11/12/building-c-8-0/
Simplifying dependency injection for IConfigureOptions with the ConfigureOptions() helper
https://andrewlock.net/simplifying-dependency-injection-for-iconfigureoptions-with-the-configureoptions-helper/
Event Emitters in Angular 
https://netbasal.com/event-emitters-in-angular-13e84ee8d28c
How to Read the RxJS 6 Sources Part 1: Understanding of() and Subscriptions
https://blog.angularindepth.com/how-to-read-the-rxjs-6-sources-part-1-understanding-of-and-subscriptions-694e7d9def6b
Theming Angular
https://medium.com/swlh/theming-angular-c869827738c3
Building APIs for developers with Identity Server 4 - Ben Cull
https://vimeo.com/300481415
ASP.NET Core 2.2 Health Checks Explained
https://blog.elmah.io/asp-net-core-2-2-health-checks-explained/
Entity framework reverse engineering
https://docs.microsoft.com/en-us/ef/core/managing-schemas/scaffolding
Entity Framework Core 2.1: Heck Yes, It’s Production Ready!
https://www.codemag.com/Article/1807071/Entity-Framework-Core-2.1-Heck-Yes-It%E2%80%99s-Production-Ready
Angular Performance Checklist
https://github.com/mgechev/angular-performance-checklist
Dynamic Nested Menus --UPdated to ng 7
https://stackblitz.com/edit/dynamic-nested-sidenav-menu?file=app%2Fapp-routing.module.ts

.NET Core Service Provider Gotchas and Less-Known Features
https://weblogs.asp.net/ricardoperes/net-core-service-provider-gotchas-and-less-known-features?utm_campaign=ASP.NET%20Weekly&utm_medium=email&utm_source=Revue%20newsletter

Complete Angular Connect LInks
https://nitayneeman.com/posts/all-talks-from-angular-connect-over-the-years-2015-and-2018/
Angular Animations(It has code in the link)
http://slides.yearofmoo.com/ng4-animations-preview/demo/
Angular + D3
https://www.youtube.com/watch?v=EMmkp9_5jlU
and the code is at 
https://github.com/seanlandsman/visualising-enterprise-data-js

Angular Vikings
https://www.youtube.com/channel/UCImlZXX470Pl8N_CUy3E2Zw/videos
Angular Connect 2018 videos
https://www.youtube.com/channel/UCzrskTiT_ObAk3xBkVxMz5g/videos
Updating Asp.Net Identity
https://docs.microsoft.com/en-us/aspnet/core/security/authentication/add-user-data?view=aspnetcore-2.1&tabs=visual-studio
Angular connect 2018 
Track 1 Day1 -- MOve ahead for some time to see the videos
https://www.youtube.com/watch?time_continue=5304&v=YMXAZFiX3kw
Track 1 Day 2
https://www.youtube.com/watch?v=2wMQTxtpvoY
Track 2 Day 1
https://www.youtube.com/watch?v=OEOrgR1g3Ks
Track2 day2
https://www.youtube.com/watch?v=3kEgYd_A0j4

Angular material
https://docs.google.com/presentation/d/1JYDT8R0wYBWg3BQV7FTsGq22TVYotE35Nvg1Da8RTcM/edit#slide=id.g46c5974fc4_0_136
https://github.com/DevVersion/ng-trello
D3 Data Visualizations with Aysegul Yonet - Real Talk JavaScript Ep 2
https://johnpapa.net/rtjs0002/
Take your Reactive forms out of your Templates!
https://www.youtube.com/watch?v=M3oy79r1KgE&feature=youtu.be&t=4063
Diagnosing .NET Core ThreadPool Starvation with PerfView (Why my service is not saturating all cores or seems to stall)
https://blogs.msdn.microsoft.com/vancem/2018/10/16/diagnosing-net-core-threadpool-starvation-with-perfview-why-my-service-is-not-saturating-all-cores-or-seems-to-stall/
Entity Framework Core: Logging
https://elanderson.net/2018/10/entity-framework-core-logging/
The Ultimate Answer To The Very Common Angular Question: subscribe() vs | async Pipe
https://blog.angularindepth.com/angular-question-rxjs-subscribe-vs-async-pipe-in-component-templates-c956c8c0c794
The dangers and gotchas of using scoped services in IConfigureOptions
https://andrewlock.net/the-dangers-and-gotchas-of-using-scoped-services-when-configuring-options-in-asp-net-core/

Fine grained change detection with Angular
https://juristr.com/blog/2016/04/angular2-change-detection/
RxJS: How to Use Type Guards with Observables
https://blog.angularindepth.com/rxjs-how-to-use-type-guards-with-observables-11cc4d4f380f

Clean Up Your Angular Form Template
https://netbasal.com/angular-clean-up-your-form-template-646faa164b1b
Show form errors on submit in Angular
https://netbasal.com/show-form-errors-on-submit-in-angular-a6a10cd3e04b
Egghead Lesson: Avoid memory leaks when subscribing to RxJS Observables in Angular Components
https://juristr.com/blog/2018/10/videolesson-avoid-memory-leaks/

Configuring named options using IConfigureNamedOptions and ConfigureAll
https://andrewlock.net/configuring-named-options-using-iconfigurenamedoptions-and-configureall/
IMPLEMENTING USER MANAGEMENT WITH ASP.NET CORE IDENTITY AND CUSTOM CLAIMS
https://damienbod.com/2018/10/30/implementing-user-management-with-asp-net-core-identity-and-custom-claims/
Content Projection With Slots In Angular Elements (>=7)
https://www.softwarearchitekt.at/post/2018/10/31/content-projection-with-slots-in-angular-elements-7.aspx
Tools used by ardalis (Steve Smith)
https://ardalis.com/tools-used
Angular Reactive Forms - Todd motto
https://www.youtube.com/watch?v=cWZDKihoMWM
Customize Material Components for your product using theme
https://www.youtube.com/watch?v=3VUMl_l-_fI
CAse studies for the above
https://material.io/design/material-studies/about-our-material-studies.html
Improve Angular’s performance through memoization and TypeScript decorators
https://blog.angularindepth.com/how-to-improve-angular-performance-by-just-adding-just-8-characters-877bde708ddd
D3 Data Visualizations with Aysegul Yonet
https://www.youtube.com/results?search_query=Aysegul+Yonet
Replace Logo with Icon on Smaller Screens
https://ardalis.com/replace-logo-with-icon-on-smaller-screens
Angular Flex Layout: The Masquerade
https://blog.angularindepth.com/angular-flex-layout-the-masquerade-58fb58d0ab45
Error Handling & Angular
https://medium.com/@aleixsuau/error-handling-angular-859d529fa53a
Javascript best practices
Replacing switch statements with Object literals
https://toddmotto.com/deprecating-the-switch-statement-for-object-literals/
The Fastest Data Access Possible with Compiled Procs
https://visualstudiomagazine.com/articles/2018/09/01/fastest-data-access.aspx
Drag and Drop in angular material
https://blog.angularindepth.com/exploring-drag-and-drop-with-the-angular-material-cdk-2e0237857290 
Who’s Afraid of Observables?
https://netbasal.com/whos-afraid-of-observables-bde0dc4f48cc
Adding decorated classes to the ASP.NET Core DI container using Scrutor
https://andrewlock.net/adding-decorated-classes-to-the-asp.net-core-di-container-using-scrutor/
PWA slides https://slides.com/webmax/workbox-frameworks/#/
Tools for Development - Ardalis
https://ardalis.com/tools-used
Top Angular CLI Flags You Should Know
https://www.youtube.com/watch?v=QgN2UiH4NB0&feature=youtu.be&a=
5 tips for javascript conditions
https://scotch.io/tutorials/5-tips-to-write-better-conditionals-in-javascript
The Difference Between Smart and Dumb Components
https://www.youtube.com/watch?v=r9vhfsnOb9o&feature=youtu.be&a=
Logging SQL and Change-Tracking Events in EF Core
https://msdn.microsoft.com/en-us/magazine/mt149362?author=Julie%20Lerman
Angular Flex-Layout: Flexbox and Grid Layout for Angular Component
https://blog.angularindepth.com/angular-flex-layout-flexbox-and-grid-layout-for-angular-component-6e7c24457b63
CREATING PDF FILES IN ASP.NET CORE
https://damienbod.com/2018/09/30/creating-pdf-files-in-asp-net-core/
subscribe() vs | async Pipe
https://medium.com/@tomastrajan/angular-question-rxjs-subscribe-vs-async-pipe-in-component-templates-c956c8c0c794
Angular  Data Table
https://www.c-sharpcorner.com/article/datatable-with-angular-5/
Free Images 
https://pixabay.com/
RxJs6.0  changes 
https://www.academind.com/learn/javascript/rxjs-6-what-changed/
https://auth0.com/blog/whats-new-in-rxjs-6/

Javacript Testing
https://www.cypress.io/
Juri Strumpflohner - Supercharge your Angular forms!
https://www.youtube.com/watch?v=XYFrWkzHVxw
Hosting asp.net core as windows service
https://elanderson.net/2018/09/host-asp-net-core-application-as-a-windows-service/
A plain English introduction to JSON web tokens (JWT): what it is and what it isn’t
https://medium.com/ag-grid/a-plain-english-introduction-to-json-web-tokens-jwt-what-it-is-and-what-it-isnt-8076ca679843
Building a CachedRepository in ASPNET Core
https://ardalis.com/building-a-cachedrepository-in-aspnet-core
Angular Progress Bars
https://malcoded.com/posts/angular-progress-bars
Tools for Performance
https://progressivetooling.com/

Carousel reference --> Rick Strahl(tweet)
http://kenwheeler.github.io/slick/
https://uppy.io/
Using UseClass, UseFactory, UseValue & UseExisting with treeshakable providers in Angular
https://blog.angularindepth.com/insiders-guide-into-interceptors-and-httpclient-mechanics-in-angular-103fbdb397bf
Insider’s guide into interceptors and HttpClient mechanics in Angular
https://blog.angularindepth.com/insiders-guide-into-interceptors-and-httpclient-mechanics-in-angular-103fbdb397bf
Testing Secure WebApi's
https://ardalis.com/test-secure-web-apis-with-visual-studio-web-tests
DevOps with ASP.NET Core and Azure
https://docs.microsoft.com/en-us/aspnet/core/azure/devops/?view=aspnetcore-2.1&WT.mc_id=-twitter-scottha
Compile-time vs. Runtime configuration of your Angular App
https://juristr.com/blog/2018/01/ng-app-runtime-config/
Where To Store Angular Configurations
https://davembush.github.io/where-to-store-angular-configurations/
IMPLEMENTING A MULTI-TENANT OIDC AZURE AD EXTERNAL LOGIN FOR IDENTITYSERVER4
https://damienbod.com/2018/08/15/implementing-a-multi-tenant-oidc-azure-ad-external-login-for-identityserver4/
Free For Students 
https://education.github.com/pack
Measuring Angular Performance
https://www.youtube.com/watch?v=x1PJn5qMUT4
Bottom app bar, inset FAB & branded components → Check out how we used #MaterialDesign in the @Google I/O 2018 app–now open source!
https://android-developers.googleblog.com/2018/08/google-releases-source-for-google-io.html
Why Developers Become Frustrated And Companies Can’t Find Talent
https://codeburst.io/why-developers-become-frustrated-and-companies-cant-find-talent-c4114d8b72ac
Angular Performance
https://www.youtube.com/watch?v=WP-d5CCuS60&feature=youtu.be
Constructing a User Interface with Angular ** PluralSight 
6 best practices for develpoing angular apps
https://medium.com/@tomastrajan/6-best-practices-pro-tips-for-angular-cli-better-developer-experience-7b328bc9db81 
Angular Console
https://www.youtube.com/watch?v=d2K2Cp8BJx0&feature=youtu.be
Seeding Related Entities in EF Core 2.1's HasData()
https://wildermuth.com/2018/08/12/Seeding-Related-Entities-in-EF-Core-2-1-s-HasData()
ASP.NET Core - What's New in ASP.NET Core 2.1
https://msdn.microsoft.com/magazine/mt829706?MC=WebDev&MC=ASPNET&MC=Vstudio&MC=JavaScript&MC=MobileDev
Practical RxJS In The Wild 🦁— Requests with concatMap() vs mergeMap() vs forkJoin()
https://blog.angularindepth.com/practical-rxjs-in-the-wild-requests-with-concatmap-vs-mergemap-vs-forkjoin-11e5b2efe293
Angular Whats Coming
https://slides.com/wassimchegham/angular-whats-coming-next-ng-talks-english/#/
Angular Forms
https://docs.google.com/presentation/d/1Zlu-9Gpz29t9j4gn8GCDwC5FPz2oAR0jKpqLuP1_K7M/edit
https://github.com/juristr/superforms-talk
https://formly-js.github.io/ngx-formly/
Angular Performance ***
https://kuncevic.github.io/presentations/how-to-improve-the-performance-of-a-single-page-application.html#/links
https://github.com/kuncevic/angular-modular-project-structure
Angular Console
https://angularconsole.com/

Sample UI application
https://www.uplabs.com/collections
This one line of Javascript made FT.com 10 times slower
https://medium.com/ft-product-technology/this-one-line-of-javascript-made-ft-com-10-times-slower-5afb02bfd93f
Best ear plugs
https://www.t3.com/features/best-ear-plugs

Adding Serilog to the ASP.NET Core Generic Host
https://andrewlock.net/adding-serilog-to-the-asp-net-core-generic-host/
Dynamic Nested Reactive Forms 
https://medium.com/@joshblf/dynamic-nested-reactive-forms-in-angular-654c1d4a769a
angular-search-experience
https://github.com/sfeir-open-source/angular-search-experience
The Science of Color Contrast — An Expert Designer’s Guide
https://medium.muz.li/the-science-of-color-contrast-an-expert-designers-guide-33e84c41d156
Learn to combine RxJs sequences with super intuitive interactive diagrams
https://blog.angularindepth.com/learn-to-combine-rxjs-sequences-with-super-intuitive-interactive-diagrams-20fce8e6511
Centralized exception handling and request validation in ASP.NET Core
https://www.strathweb.com/2018/07/centralized-exception-handling-and-request-validation-in-asp-net-core/
Implementing advanced DOM manipulation scenarios - Maxim NgWizard Koretskyi
https://www.youtube.com/watch?v=vz9cNCkaPsY&index=2&list=WL
https://swissangular.com/2018/08/01/weekly-2018-08-01/
AngularLocalizationAspNetCore
https://github.com/damienbod/AngularLocalizationAspNetCore
Angular Elements, Part I: A Dynamic Dashboard In Four Steps With Web Components
https://www.softwarearchitekt.at/post/2018/07/13/angular-elements-part-i-a-dynamic-dashboard-in-four-steps-with-web-components.aspx
How to manually bootstrap an Angular application
https://blog.angularindepth.com/how-to-manually-bootstrap-an-angular-application-9a36ccf86429
Observable details
https://netbasal.com/whos-afraid-of-observables-bde0dc4f48cc
Qualities of good leader - google
https://www.inc.com/justin-bariso/google-spent-a-decade-researching-what-makes-a-great-boss-they-came-up-with-these-10-things.html
Angular Elements, Part I: A Dynamic Dashboard In Four Steps With Web Components
https://www.softwarearchitekt.at/post/2018/07/13/angular-elements-part-i-a-dynamic-dashboard-in-four-steps-with-web-components.aspx
Solving first world problems with .NET Core and SignalR | Liam Elliott
https://tv.ssw.com/7477/solving-first-world-problems-with-net-core-and-signalr-liam-elliott?WT.mc_id=link-twitter-jeliknes
EF Core Samples - Julier Lerman
https://www.codemag.com/article/1807071?utm_source=twitter&utm_medium=social-owned&utm_campaign=sm-articles
EF Core Power Tools
https://marketplace.visualstudio.com/items?itemName=ErikEJ.EFCorePowerTools
SQL Server on Linux or in Docker plus cross-platform SQL Operations Studio
https://www.hanselman.com/blog/SQLServerOnLinuxOrInDockerPlusCrossplatformSQLOperationsStudio.aspx
RxJS with Ben Lesh, Tracy Lee, and Jay Phelps
https://devchat.tv/adv-in-angular/aia-199-rxjs-with-ben-lesh-tracy-lee-and-jay-phelps
Introducing the New KeyValuePipe in Angular
https://netbasal.com/introducing-the-new-keyvaluepipe-in-angular-435ac2205c72
 Angular for Designers w/ Stephen Fluin
https://www.youtube.com/watch?v=Sld8hxW4VLY
Working with DOM in Angular: unexpected consequences and optimization techniques
https://blog.angularindepth.com/working-with-dom-in-angular-unexpected-consequences-and-optimization-techniques-682ac09f6866
Counting Who's Online... with SignalR!
https://mailchi.mp/ardalis/dev-tip-1379121
Reusing Angular code across mutiple apps
https://www.youtube.com/watch?v=0N589xX2ZQw

Using Angular Forms with ag-Grid
https://medium.com/ag-grid/using-angular-forms-with-ag-grid-1efe00265535
Angular CDK Tables
https://blog.angularindepth.com/angular-cdk-tables-1537774d7c99
Clearing and Setting NodeJs Timers
https://nodejs.org/en/docs/guides/timers-in-node/

The Extensive Guide to Creating Streams in RxJS
https://blog.angularindepth.com/the-extensive-guide-to-creating-streams-in-rxjs-aaa02baaff9a
Clean Architecture - Steve Ardalis ***
https://www.youtube.com/watch?v=k8cZUW4MS3I
Entity Framework Core – validating data and catching SQL errors
https://www.thereformedprogrammer.net/entity-framework-core-validating-data-and-catching-sql-errors/?utm_campaign=Revue%20newsletter&utm_medium=Newsletter&utm_source=ASP.NET%20Weekly
Unit Testing in ASP.NET Core Web API
https://code-maze.com/unit-testing-aspnetcore-web-api/
Angular Performance - Change Detection
https://blog.angularindepth.com/boosting-performance-of-angular-applications-with-manual-change-detection-42cb396110fb
https://blog.angularindepth.com/everything-you-need-to-know-about-change-detection-in-angular-8006c51d206f
https://blog.thoughtram.io/angular/2016/02/22/angular-2-change-detection-explained.html#performance
https://blog.angular-university.io/how-does-angular-2-change-detection-really-work/
https://www.youtube.com/watch?v=CUxD91DWkGM   ***
https://github.com/thoughtram/angular2-change-detection-demos 
Optimally Configuring Entity Framework Core
https://rehansaeed.com/optimally-configuring-entity-framework-core/
.NET Core Code Coverage as a Global Tool with coverlet
https://www.hanselman.com/blog/NETCoreCodeCoverageAsAGlobalToolWithCoverlet.aspx
Building the Google Photos Web UI
https://medium.com/google-design/google-photos-45b714dfbed1
One-way template expression binding mechanism in Angular
https://blog.angularindepth.com/one-way-template-expression-binding-mechanism-in-angular-5867b0dd7cb9
Boosting Performance With The New updateOn Option in Angular v5
https://netbasal.com/boosting-performance-with-the-new-updateon-option-in-angular-v5-18857279ace2
unsubscribing routes
https://www.youtube.com/watch?v=Sk5jOAGl20o
Coolest colors ***
https://webkul.github.io/coolhue/
SQl Operations Studio
https://blog.verslu.is/tools/sql-operations-studio-first-look/
Build Real-time Applications with ASP.NET Core SignalR
https://www.codemag.com/article/1807061?platform=hootsuite
Object.assign() vs Object Spread { … } In Angular Ngrx Reducers
https://medium.com/@tomastrajan/object-assign-vs-object-spread-in-angular-ngrx-reducers-3d62ecb4a4b0
The Complete Illustrated Flexbox Tutorial
https://medium.freecodecamp.org/the-complete-illustrated-flexbox-tutorial-d35c085dbf35
7 Tips for Troubleshooting ASP.NET Core Startup Errors
https://odetocode.com/blogs/scott/archive/2018/07/16/7-tips-for-troubleshooting-asp-net-core-startup-errors.aspx
Memory Leak links ***
https://developers.google.com/web/tools/chrome-devtools/memory-problems/heap-snapshots
https://developers.google.com/web/tools/chrome-devtools/memory-problems/#narrow-down-causes-of-memory-leaks


Angular Elements, Part I: A Dynamic Dashboard In Four Steps With Web Components
https://www.softwarearchitekt.at/post/2018/07/13/angular-elements-part-i-a-dynamic-dashboard-in-four-steps-with-web-components.aspx
Using Elasticsearch with ASP.NET Core and Docker
https://miroslavpopovic.com/posts/2018/07/elasticsearch-with-aspnet-core-and-docker
Authentication and authorization in ASP.NET Core SignalR
https://docs.microsoft.com/en-us/aspnet/core/signalr/authn-and-authz?view=aspnetcore-2.1
preventing memory leaks in angular
https://www.youtube.com/watch?v=1pCulBaw2sI
Angular Top 10 Articles for the Past Month (v.July 2018)
https://medium.mybridge.co/angular-top-10-articles-for-the-past-month-v-july-2018-d166b4667a4b
Overriding externally set headers and HTTP status codes in ASP.NET Core
https://andrewlock.net/adding-validation-to-strongly-typed-configuration-objects-in-asp-net-core/
Edit and produce videos in browser in angular
https://app.clipchamp.com/
Adding validation to strongly typed configuration objects in ASP.NET Core
https://andrewlock.net/adding-validation-to-strongly-typed-configuration-objects-in-asp-net-core/
Clearing Memory
https://github.com/angular/angular/issues/13725

Memory Management in JS
https://github.com/captainsafia/memory-management-in-js/blob/master/memory-management-in-js.ipynb
Health monitoring in asp.net core
https://docs.microsoft.com/en-us/dotnet/standard/microservices-architecture/implement-resilient-applications/monitor-app-health
Latest Chrome EV version
https://www.google.com/chrome/browser/canary.html
Enabling source maps in chrome dev
https://developers.google.com/web/tools/chrome-devtools/javascript/source-maps

Q&A with Brock Allen: Top Tips for Securing ASP.NET Core
https://visualstudiomagazine.com/articles/2018/07/09/aspnet-security-tips.aspx
The Extensive Guide to Creating Streams in RxJS
https://blog.angularindepth.com/the-extensive-guide-to-creating-streams-in-rxjs-aaa02baaff9a
Cleaner API Code with ResultFilter and ValueTuple
https://github.com/KevinDockx/CleanCodeResultFilterSample
Optimally Configuring Entity Framework Core
https://rehansaeed.com/optimally-configuring-entity-framework-core/
Deploying an ASP.NET Core Application to Amazon Web Services
https://itnext.io/deploying-an-asp-net-core-application-to-amazon-web-services-c0d1be48d44b
Making Javascript tolerable - TypeScript
https://www.youtube.com/watch?v=L7IY9vKO2Bw&feature=youtu.be
Using global tool "dotnet outdated" to check for the latest NuGet package updates
https://tattoocoder.com/using-global-tool-dotnet-outdated-to-check-for-the-latest-nuget-package-updates/
RxJS: Eight Operators Worth Getting to Know
https://netbasal.com/rxjs-eight-operators-worth-getting-to-know-2b6c18e601d
PWA using Angular ***
https://www.youtube.com/watch?v=xmiX0N4RGFQ
Angular Caching --> See angular Air on angular caching ***
Migrating to Entity Framework Core Seed Data
https://rehansaeed.com/migrating-to-entity-framework-core-seed-data/
Deploying an ASP.NET Core Application to Microsoft Azure
https://itnext.io/deploying-an-asp-net-core-application-to-microsoft-azure-a3a1481fba78
Asp.net core signal R and angular
https://github.com/FabianGosebrink/ASPNETCore-Angular-SignalR-Typescript
https://speakerdeck.com/fabiangosebrink/real-time-web-applications-with-angular-and-asp-dot-net-core-signalr
ASP.NET CORE + ANGULAR PHOTO BOOTH APP
https://davidpine.net/blog/photo-booth/
angular-consume-asp-net-core-signalr-values-in-an-angular-application
https://egghead.io/lessons/angular-consume-asp-net-core-signalr-values-in-an-angular-application
Tip from Stephen Fluin ***
Here's your #Angular performance tip of the day. MEASURE YOUR BUNDLES:
ng build --prod --source-map
npx source-map-explorer dist/*/main*js

Handling Observables with NgIf and the Async Pipe
https://toddmotto.com/angular-ngif-async-pipe
https://blog.thoughtram.io/angular/2017/02/27/three-things-you-didnt-know-about-the-async-pipe.html
https://medium.com/@luukgruijs/understanding-creating-and-subscribing-to-observables-in-angular-426dbf0b04a3
Art to remember / forget ***
https://www.pluralsight.com/resource-center/infographics/discover-the-science-behind-forgetting-and-conquer-it
Sample of using async pipe in html for http calls --Min 13:00 Stephen Fluin ***
https://www.youtube.com/watch?v=Ad3fj9V7s6A&feature=youtu.be&a=

Understanding Angular Structural Directives
https://netbasal.com/understanding-angular-structural-directives-659acd0f67e
Observables are “just functions”, but also collections… How do I name them?
https://medium.com/@benlesh/observables-are-just-functions-but-also-collections-how-do-i-name-them-918c5ce2f64
Writing APIs in ASP.NET Core 2.1 with the ApiController Attribute
https://rolandguijt.com/the-good-apicontroller-does-in-asp-net-core-2-1/
Deploying an ASP.NET Core Application to Amazon Web Services
https://elanderson.net/2018/06/deploying-an-asp-net-core-application-to-amazon-web-services/
VSTS and EF Core Migrations
https://blog.johnnyreilly.com/2018/06/vsts-and-ef-core-migrations.html?spref=tw
barry dorams *** https://idunno.org/
pwa with angular sample and slide
https://github.com/thinktecture/hackschool-pwa
https://speakerdeck.com/steffenjahr/web-goes-native-progressive-web-apps-pwa-with-angular-in-action?slide=33
https://www.slideshare.net/webmaxru/presentations
@aspnet core + @angular photo booth app, do it yourself
https://davidpine.net/blog/photo-booth/
Entity Framework Core with multiple DB Contexts, Schemas and Projects
https://www.codeproject.com/Articles/1237253/Entity-Framework-Core-with-multiple-DB-Contexts-Sc
NDC Oslo 2018 ngvikings ***
Reactive Sticky Header in Angular
https://netbasal.com/reactive-sticky-header-in-angular-12dbffb3f1d3
How to Do JWT Authentication with an Angular 6 SPA
https://www.toptal.com/angular/angular-6-jwt-authentication
Fast HTTP Caching With Angular HTTP Observables ** Steven fluin
https://www.youtube.com/watch?v=Yf1FfhMetjs&feature=youtu.be&a=
Migrate from ASP.NET Core 2.0 to 2.1
https://docs.microsoft.com/en-us/aspnet/core/migration/20_21?view=aspnetcore-2.1
angular-consume-asp-net-core-signalr-values-in-an-angular-application
https://egghead.io/lessons/angular-consume-asp-net-core-signalr-values-in-an-angular-application
Staying up-to-date with .NET Container Images
https://blogs.msdn.microsoft.com/dotnet/2018/06/18/staying-up-to-date-with-net-container-images/
Optimized Angular apps: smaller, faster, better - Maxim Salnikov
https://www.youtube.com/watch?v=K0IhJ99D_vw&feature=youtu.be&t=20m50s
Deploying an ASP.NET Core Application to Google Cloud Platform
https://elanderson.net/2018/06/deploying-an-asp-net-core-application-to-google-cloud-platform/

Identity Server 4 slides ***
https://speakerdeck.com/leastprivilege/authorization-for-modern-applications?slide=1
UPdating angular to 6 and asp.net core to 2.1
https://github.com/damienbod/AngularAutoSaveCommands ** Damien Bod
8 Tips for Maximizing Your Productivity
https://blog.codewithdan.com/2018/06/15/8-tips-for-maximizing-your-productivity/?platform=hootsuite - Dan Wahlin **
Everything you need to know about debugging Angular applications
https://blog.angularindepth.com/everything-you-need-to-know-about-debugging-angular-applications-d308ed8a51b4
Migrating Angular Apps to RxJS v6 Best Practices
https://www.youtube.com/watch?v=w35u1TIhxhc&feature=youtu.be&a=

ASP.NET Core Identity Series – Deep dive in Authorization
https://chsakell.com/2018/06/13/asp-net-core-identity-series-deep-dive-in-authorization/
ASP.NET Core Swagger UI Authorization using IdentityServer4
https://www.scottbrady91.com/Identity-Server/ASPNET-Core-Swagger-UI-Authorization-using-IdentityServer4
Angular Material  ***
https://egghead.io/courses/structure-angular-apps-with-angular-material-components
Deploy an Angular Application to IIS
https://blog.angularindepth.com/deploy-an-angular-application-to-iis-60a0897742e7
External JavaScript dependencies in Typescript and Angular 2
https://weblog.west-wind.com/posts/2016/Sep/12/External-JavaScript-dependencies-in-Typescript-and-Angular-2
How to Modify Visual Studio 2017 or Install Preview Versions
https://ardalis.com/how-to-modify-visual-studio-2017-or-install-preview-versions
The complete guide to Angular Material Themes
https://medium.com/@tomastrajan/the-complete-guide-to-angular-material-themes-4d165a9d24d1
Asp.net COre nested apps with identity server 4
http://dhickey.ie/2018/06/09/aspnet-core-nested-apps/
Angular Material File Tree
https://material-tree.stackblitz.io/
Key MIcrosoft Sessions
https://mybuild.microsoft.com/sessions?icid=azure_blog_post_event_recap
Entity Framework Core Power Tools adds support for .NET Core 2.1 / EF Core 2.1 projects
https://github.com/ErikEJ/EFCorePowerTools/wiki
Creating PWA with Angular 6 using Angular Material
https://www.youtube.com/watch?v=0UKJbtdPx4I
Setting up Angular 6 SEO in a Few Seconds? I'll show you how
https://www.youtube.com/watch?time_continue=2&v=hxG9nuvnh-A

Creating Self Signed Certificate
https://manuel-rauber.com/2018/06/04/how-to-create-a-self-signed-san-certificate-the-easy-way/
Error Handling in Angular
https://medium.com/@aleixsuau/error-handling-angular-859d529fa53a
Using Trello in angular
https://stackblitz.com/edit/trello-example?file=src%2Fapp%2Fapp.component.ts
Angular Performance ***
https://slides.com/webmax/angular-perf-amsterdamjs#/
https://github.com/webmaxru/angular-perf
Good website on angular in depth
https://blog.angularindepth.com/insiders-guide-into-interceptors-and-httpclient-mechanics-in-angular-103fbdb397bf
Angular Theming
https://stackblitz.com/edit/angular-themeing?file=src%2Fapp%2Fapp.component.ts
Logo in the application --> Use reference of Green Nations and use the same logo and modify it as required so that the dimensions remain the same as looks OK on screen
Pass http://ASP.NET  Core Appsettings Values to Angular via an API Call #aspnetcore #angular ****
https://elanderson.net/2018/05/pass-asp-net-core-appsettings-values-to-angular-via-an-api-call/
Elon Musk - Productivity Tips
https://www.thriveglobal.com/stories/29697-elon-musk-emailed-tesla-employees-tips-on-how-to-be-more-productive-these-are-his-7-suggestions?utm_source=Arianna&utm_medium=LinkedIn
Hot Visual Studio Extensions ***
https://channel9.msdn.com/Shows/Visual-Studio-Toolbox/Hot-Extensions
OpenID Connect in Depth Code and Slides - Kevin Dockx ***
https://www.kevindockx.com/techorama-session-openid-connect-in-depth-code-and-slides/
Ef Core Power Tools
https://github.com/ErikEJ/EFCorePowerTools/wiki/Power-Tools
asp.net core security with identity server 4 Damien Bod ***
https://github.com/damienbod/presentations/tree/master/.NET%20Group%20Zurich
https://github.com/damienbod/AspNetCoreWindowsAuth
Paste jSon as Code in VS Code extension
https://marketplace.visualstudio.com/items?itemName=quicktype.quicktype&WT.mc_id=vscode-twitter-shboyer
DevOps https://medium.com/pluralsight/featured-channel-devops-a127f8d7eef3 ***
Performance Benchmarks
http://www.techempower.com/benchmarks/
Angular 6 and asp.net core 2.1 -- Dan Wahlin ***
https://github.com/DanWahlin/Angular-ASPNET-Core-Seed?platform=hootsuite
Angular Material 6 with samples
https://docs.google.com/presentation/d/1yXMuzIqlWcF2RRkBgg8B7crQSN4CMtW91d6wBt_QeuE/edit#slide=id.g39e1f5b24d_0_128
Updating my AlbumViewer to ASP.NET Core 2.1 and Angular 6.0 -- Rick Strawl ***
https://weblog.west-wind.com/posts/2018/May/09/Updating-my-AlbumViewer-to-ASPNET-Core-21-and-Angular-60
OAUTH AUTHENTICATION WITH PKCE FOR A .NET CORE CONSOLE NATIVE APPLICATION - identity server 
https://damienbod.com/2018/04/25/oauth-authentication-with-pkce-for-a-net-core-console-native-application/
Supporting both Local and Windows Authentication in http://ASP.NET  Core MVC using IdentityServer4
https://damienbod.com/2018/04/15/supporting-both-local-and-windows-authentication-in-asp-net-core-mvc-using-identityserver4/
https://loiane.com/2018/05/upgrading-to-angular-v6/
Functional Programming in js - map, filters arrays ....
https://www.telerik.com/blogs/functional-programming-with-javascript-object-arrays
What's new in Angular (Google I/O '18)
https://www.youtube.com/watch?v=jnp_ny4SOQE&feature=youtu.be
Updating my AlbumViewer to ASP.NET Core 2.1 and Angular 6.0 - Rick Strawl ***
https://weblog.west-wind.com/posts/2018/May/09/Updating-my-AlbumViewer-to-ASPNET-Core-21-and-Angular-60
angular material design guidelines
https://material.io/
HTTP angular interceptor
https://stackblitz.com/edit/angular-fake-http-response?file=src%2Fapp%2Fhttp.interceptor.ts
Updated: http://ASP.NET  Core 2.1 rc1, SignalR  2.1 rc1 with Angular 6
https://github.com/damienbod/AspNetCoreAngularSignalR
https://github.com/damienbod/AspNetCoreAngularSignalRSecurity
Upgrading an Application to Angular 6: Step By Step
https://blog.codewithdan.com/2018/05/03/upgrading-an-application-to-angular-6-step-by-step/?platform=hootsuite
http://ASP.NET  Core OIDC Hybrid Flow with Web API, IdentityServer4 NWebSec
Updated to .NET Core 2.1 preview 2, new Identity Views, 2FA Authenticator, IHttpClientFactory, bootstrap 4.1.0
https://github.com/damienbod/AspNetCoreHybridFlowWithApi
PWA - 
https://www.youtube.com/watch?v=goafiwzhKMI

6 Best Practices & Pro Tips when using Angular CLI
https://medium.com/@tomastrajan/6-best-practices-pro-tips-for-angular-cli-better-developer-experience-7b328bc9db81
Integrating Angular Unit Tests With Visual Studio Team Services (VSTS) Using Headless Chrome and Puppeteer
https://blogs.msdn.microsoft.com/wael-kdouh/2018/05/03/integrating-angular-unit-tests-with-visual-studio-team-services-vsts-using-headless-chrome-and-puppeteer/
pwa with ng
https://pwa.ng/
Upgrading an Application to Angular 6: Step By Step
angular cli 6
https://www.youtube.com/watch?v=IZEolKjcjks&feature=youtu.be
https://blog.codewithdan.com/2018/05/03/upgrading-an-application-to-angular-6-step-by-step/?platform=hootsuite
ng conf 2018
https://blog.angular.io/trip-report-from-ng-conf-2018-1e8654053205
Starting with Angular and Microsoft's Face Recognition API
https://offering.solutions/blog/articles/2018/04/23/starting-with-angular-and-microsoft-face-recognition-api/
Adding an external Microsoft login to IdentityServer4
https://github.com/damienbod/AspNetCoreID4External
Great Angular Material Components samples - Michael Prentice ****
https://stackblitz.com/@Splaktar
1. Dynamic Flow Button
2.Responsive Button
3.Dynamic Nested Top Nav Menu
4.Dynamic Nested Side Nav Menu
5. Dynamic Tab Navigation
etc


Angular Material 
https://www.youtube.com/watch?v=JG8Eh-WzpNc

Dynamic nested menus in angular material
https://github.com/angular/material2/issues/7434
https://stackblitz.com/edit/dynamic-nested-menus?file=app%2Fapp.component.ts
https://stackblitz.com/edit/dynamic-nested-topnav-menu?file=app%2Fapp.component.html

Opening Material Menu programmatically
https://stackoverflow.com/questions/47118412/how-to-open-mat-menu-programmatically
angular PWA guide
https://pwa.ng/
Identity Server 4 angular 5 asp.net core 2 with multi tenancy - Kevin Dockx ***
https://github.com/KevinDockx/OpenIDConnectInDepth
Angular anf flex layout
https://www.youtube.com/watch?v=geqjUtKJX5s
Integrating Google Tez in your application
https://developers.google.com/tez/documentation/android/in-app-payments
Update to angular 6 guide
https://update.angular.io/
Custom Async Validators in Angular
https://alligator.io/angular/async-validators/
PWA summit
https://www.youtube.com/watch?v=uHgqWg3OIIo&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb
Identity Server 4 for console apps
https://damienbod.com/2018/04/25/oauth-authentication-with-pkce-for-a-net-core-console-native-application/
Web Api's in asp.net core 2.1
https://docs.microsoft.com/en-us/aspnet/core/web-api/?view=aspnetcore-2.1#annotate-class-with-apicontrollerattribute
Azure samples in .net
https://docs.microsoft.com/en-us/dotnet/azure/dotnet-samples?view=azure-dotnet&WT.mc_id=samples-twitter-shboyer

Migrating RxJs 5.0 to 6.0
RxJS 6.0.0 is out! You can migrate your TypeScript application automatically with:

```
npm i -g rxjs-tslint
rxjs-5-to-6-migrate -p [path/to/tsconfig.json]
```
Breaking from a loop in Typescript
http://sajanmaharjan.com.np/2016/08/12/javascript-break-foreach/

VS Code features
https://vscodecandothat.com/
Angular Security best practices
https://angular.io/guide/security
ng conf 2018 videos and slides link
https://nitayneeman.com/posts/all-talks-from-ng-conf-2018/
http://confsnap.com/event/ng-conf-18
Building a .NET Core Configuration Source
https://wildermuth.com/2018/04/15/Building-a-NET-Core-Configuration-Source
Scott Hanselman 2018 recommendation
https://app.pluralsight.com/channels/details/440fc1d5-a29a-42d8-9cb5-dbcd3d14d20e?oid=&promo=&utm_campaign=&utm_content=&utm_medium=partner_organic_social&utm_source=partner_campaign&utm_term=&vid=7010a0000024OypAAE
8 HOUR ASP.NET CORE WORKSHOP!
https://www.youtube.com/watch?v=--lYHxrsLsc&feature=youtu.be&a=
Supporting both Local and Windows Authentication in #aspnetcore MVC using #IdentityServer4
https://damienbod.com/2018/04/15/supporting-both-local-and-windows-authentication-in-asp-net-core-mvc-using-identityserver4/
UPdating to angular 6
https://www.youtube.com/watch?v=vLdulw3Cp28
Angular Material Theme
https://medium.com/@tomastrajan/the-complete-guide-to-angular-material-themes-4d165a9d24d1
RxJs samples
https://blog.angularindepth.com/practical-rxjs-in-the-wild-requests-with-concatmap-vs-mergemap-vs-forkjoin-11e5b2efe293
Angular Vienna, How to boost your web development efficiency, April 2018
https://www.youtube.com/watch?v=708el7zgGfY
Steps for angular material upgrade to 6.0 version
The latest Angular Material RC includes tooling to help update from v5 to v6. We'd love people to try this and let us know how it goes! 

1) Update to a v6 RC for Angular CLI (currently 6.0.0-rc.4)
2) Install Angular CDK/Material 6.0.0-rc.2
3) ng update @angular/material --next

Updates and Notifications with the Angular Service Worker
https://www.youtube.com/watch?v=eoaE0M_DRFI&feature=youtu.be&a=
GraphQL with ASP.NET Core
http://fiyazhasan.me/graphql-with-asp-net-core-part-iii-dependency-injection/
Create a build pipeline for Angular and ASP.NET Core apps with Visual Studio Team Services
https://offering.solutions/blog/articles/2018/03/08/create-build-pipeline-for-angular-and-aspnetcore-app-with-visual-studio-team-services/

Extract an #angular module from an app into a standalone library, distributable over npm with ng-packagr
https://egghead.io/lessons/angular-extract-an-angular-module-into-a-separate-library-with-ng-packagr

Identity Server4 on nginx -- Bad gateway error . Only this setting is not needed
large_client_header_buffers 4 16k;

https://stackoverflow.com/questions/48964429/net-core-behind-nginx-returns-502-bad-gateway-after-authentication-by-identitys


13 Skills You Should Still Practice And Hone As A CTO
https://www.forbes.com/sites/forbestechcouncil/2018/03/26/13-skills-you-should-still-practice-and-hone-as-a-cto/#2582045b2bac
Sample angular projects
https://angulardoc.org/
File upload with angular and webapi
https://www.youtube.com/watch?v=c61wr1ZsHzY
Creating a .NET Core global CLI tool for squashing images with the TinyPNG AP
https://andrewlock.net/creating-a-net-core-global-cli-tool-for-squashing-images-with-the-tinypng-api/

Creating an OpenID connect system with Angular 5 and Identity server 
https://blog.christianlydemann.com/post/openid-connect-part1/

Binding asp.net core application to specific port (Specially useful when deploying to Unix where it always defaults to port 5000 -- Not so in Windiws which reads from the launchSettings)
https://stackoverflow.com/questions/37365277/how-to-specify-the-port-an-asp-net-core-application-is-hosted-on

An Overview of JavaScript Testing in 2018 ***
https://medium.com/welldone-software/an-overview-of-javascript-testing-in-2018-f68950900bc3

How to get https working on local machine in 5 minutes
https://medium.freecodecamp.org/how-to-get-https-working-on-your-local-development-environment-in-5-minutes-7af615770eec
Google JS style Guide
https://medium.freecodecamp.org/google-publishes-a-javascript-style-guide-here-are-some-key-lessons-1810b8ad050b

Distributed Transactions using Sql & .Net
https://www.youtube.com/watch?v=2K1xVNpvkIw
COnfiguring Url's with Kestrel / IIS
https://andrewlock.net/configuring-urls-with-kestrel-iis-and-iis-express-with-asp-net-core/
Deploying Angular to IIS
https://blog.angularindepth.com/deploy-an-angular-application-to-iis-60a0897742e7

Hosting on Kestrel
https://docs.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel?tabs=aspnetcore2x

Asp.net core hosting
https://docs.microsoft.com/en-us/aspnet/core/fundamentals/hosting?tabs=aspnetcore2x
Conquer Forgetting
https://www.pluralsight.com/resource-center/infographics/discover-the-science-behind-forgetting-and-conquer-it
Modern Tech Companies ***
https://www.pluralsight.com/resource-center/guides/modern_tech_teams
Angular Material Theming
https://medium.com/@tomastrajan/the-complete-guide-to-angular-material-themes-4d165a9d24d1

6 Best Practices & Pro Tips when using Angular CLI / Angular Architecture
https://medium.com/@tomastrajan/6-best-practices-pro-tips-for-angular-cli-better-developer-experience-7b328bc9db81

Deploying Identity Server on nginx
https://github.com/aspnet/BasicMiddleware/issues/233

https://github.com/IdentityServer/IdentityServer4/issues/1183

https://github.com/IdentityServer/IdentityServer4/issues/851

https://github.com/aspnet/Docs/issues/2384

https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/linux-nginx?tabs=aspnetcore2x

USING MESSAGE PACK WITH ASP.NET CORE SIGNALR
https://damienbod.com/2018/03/19/using-message-pack-with-asp-net-core-signalr/

 @angular #aspnetcore uses now #signalr to sync items 
https://github.com/FabianGosebrink/ASPNETCore-Angular-Ngrx
Ngxs-Pizza-Order
https://github.com/tommythongnguyen/Ngxs-Pizza-Order
Create a build pipeline for Angular and ASP.NET Core apps with Visual Studio Team Services
https://offering.solutions/blog/articles/2018/03/08/create-build-pipeline-for-angular-and-aspnetcore-app-with-visual-studio-team-services/
DDD with EF
https://www.thereformedprogrammer.net/creating-domain-driven-design-entity-classes-with-entity-framework-core/
ASP.NET Core 2 Fails to Publish With Angular 5
https://elanderson.net/2018/03/asp-net-core-2-fails-to-publish-with-angular-5/
PWA --
https://www.youtube.com/watch?v=LKqPvANj8O8&list=PLVI0Ut22uwY4UC1v5fUvi2RIU4R4jPkba&index=2
ngvikings 2018 ***
https://www.youtube.com/watch?v=qWmqiYDrnDc&list=PLVI0Ut22uwY4UC1v5fUvi2RIU4R4jPkba&sns=tw
EF Core tools and extensions ***
https://docs.microsoft.com/en-us/ef/core/extensions/
Saving Related Data in EF
https://docs.microsoft.com/en-us/ef/core/saving/related-data
Api feature folders
https://ardalis.com/api-feature-folders
Asp.net standup
https://live.asp.net/
 Deoms with Angular ***
https://www.youtube.com/demoswithangular
#Angular Material Context Menu Demo using the CDK - 
https://github.com/angular/material2/issues/5007
https://stackblitz.com/edit/contexts-menu
https://github.com/angular/material2/issues/5007
First look of Asp .Net Core 2.1 preview 1: Convert existing .Net Core application to .Net Core 2.1
https://neelbhatt.com/2018/03/01/first-look-of-asp-net-core-2-1-preview-1-convert-existing-net-core-application-to-net-core-2-1/
Upgrading an ASP.NET Core 2.0 application to ASP.NET Core 2.1 (preview 1)
https://www.stevejgordon.co.uk/upgrading-aspnet-core-2-application-aspnet-core-2-1-preview-1
NDC London 2018 ****
https://www.youtube.com/watch?v=grr09e_cH_c&list=PLhDWkstY_bLCaweW8IdHThFvNl_HAnuVh

Typescript - John Papa /Anders heilberg ***
https://www.youtube.com/watch?v=NrdrpKE1Ls4&index=6&list=PLlrxD0HtieHgugDxYBujMFnvSveH4fgWN
Upgrading Asp.net core 2.0 --> 2.1
https://www.stevejgordon.co.uk/upgrading-aspnet-core-2-application-aspnet-core-2-1-preview-1
Angular Search
https://blog.algolia.com/bringing-search-to-angular/
Asp.net core standup meeting
https://www.one-tab.com/page/76rrxJXmSt6T63VuskUgzA
Avoiding Entity Framework Slowdown
https://visualstudiomagazine.com/blogs/tool-tracker/2018/02/avoiding-ef-slowdown.aspx

Angular Mat Table using FormArray
https://github.com/angular/material2/issues/9117
Angular PWA
https://www.youtube.com/watch?v=vUFC47dFudA&feature=youtu.be&a=
Angular Playbook
https://angularplaybook.com/courses/285976/lectures/4404784
Angular Material Chip List
https://github.com/angular/material2/blob/master/src/lib/chips/chip-list.spec.ts
Encapsulated Collections in Entity Framework Core
https://ardalis.com/encapsulated-collections-in-entity-framework-core
Byte Arrays and ASP.NET Core Web APIs
https://odetocode.com/blogs/scott/archive/2018/02/22/byte-arrays-and-asp-net-core-web-apis.aspx
Filtering in angular - deborah
https://blogs.msmvps.com/deborahk/filtering-in-angular/

RxJs
http://reactive.how/
linq
https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/basic-linq-query-operations?utm_content=buffer56f3b&utm_medium=social&utm_source=twitter.com
rxjs
http://rxmarbles.com/
Top 10 Angular Articles
https://blog.angularindepth.com/top-10-angular-articles-in-2017-from-angularindepth-you-really-want-to-read-153ae6e497d4
Enhanced *ngIf and *ngFor in Angular version 4.0.0
https://juristr.com/blog/2017/06/new-enhanced-ngIf-and-ngFor/
Uniqueifier details in SQL Server
https://blogs.msdn.microsoft.com/luti/2018/02/16/uniqueifier-details-in-sql-server/
File Uploads with Angular Reactive Forms
https://medium.com/@amcdnl/file-uploads-with-angular-reactive-forms-960fd0b34cb5
Diagnosing issues in ASP.NET Core Applications - David Fowler & Damian Edwards - NDC london 2018 ***
https://www.youtube.com/watch?v=RYI0DHoIVaA
Code for the above at
https://github.com/davidfowl/NdcLondon2018
and the blocking code detector for the above at
https://github.com/benaadams/ben.blockingdetector
Logging and Using Services in Startup in ASPNET Core Apps
https://ardalis.com/logging-and-using-services-in-startup-in-aspnet-core-apps
Advanced Validation with Angular Reactive Forms
https://medium.com/@amcdnl/advanced-validation-with-angular-reactive-forms-2929759bf6e3
A to-do list for new ASP.NET Core projects ***
https://biarity.gitlab.io/2018/02/08/asp-net-core-todo/

JavaScript let const and var
https://ardalis.com/javascript-let-const-and-var
Handling Observables with NgIf and the Async Pipe
https://toddmotto.com/angular-ngif-async-pipe
Serilog tutorial
https://blog.getseq.net/serilog-tutorial/

Angular Reactive Forms
https://www.youtube.com/watch?v=cWZDKihoMWM&t=1539s
https://github.com/toddmotto/angular-pizza-creator
Strongly types enums in C#
https://ardalis.com/listing-strongly-typed-enum-options-in-c

Sharing appsettings.json configuration files between projects in ASP.NET Core
https://andrewlock.net/sharing-appsettings-json-configuration-files-between-projects-in-asp-net-core/?utm_content=buffer8a3c7&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer
Faster angular applications
https://www.youtube.com/watch?v=HKoXyDfyAXE
.net core 2.1 roadmap and samples
https://channel9.msdn.com/Shows/On-NET/NET-Core-21-Roadmap-PT2
ngAtlanta 2018 - Breaking Down Reactive Forms
https://www.youtube.com/watch?v=o1X5ZzFj4JE
Angular Playground V3, Theory of RxJS, Packaging Angular Libraries
https://www.youtube.com/watch?v=QfvwQEJVOig
How To Style Angular Application Loading With Angular CLI Like a Boss
https://medium.com/@tomastrajan/how-to-style-angular-application-loading-with-angular-cli-like-a-boss-cdd4f5358554
Json in sql server
https://paper.li/ErikEJ/1326109879#/
No Sql in sql server
https://borntolearn.mslearn.net/b/weblog/posts/the-what-why-and-how-of-nosql
Angular Material Free Course
https://egghead.io/courses/structure-angular-apps-with-angular-material-components?utm_content=bufferada7a&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer
Reference for Nested angular FormArray
https://embed.plnkr.co/plunk/rjzrwN
https://medium.com/spektrakel-blog/angular2-building-nested-reactive-forms-7978ecd145e4
Two gotchas with scoped and singleton dependencies in ASP.NET Core
https://blog.markvincze.com/two-gotchas-with-scoped-and-singleton-dependencies-in-asp-net-core/
building static website
https://eventil.com/presentations/RDsWJr?utm_source=Twitter&utm_medium=Tweet&utm_campaign=Twitter_Presentations&utm_term=Clojure&utm_content=past

angular 5 snippets
https://marketplace.visualstudio.com/items?itemName=johnpapa.Angular2
How to Change the Scale in a Visio Drawing
https://ardalis.com/how-to-change-drawing-scale-in-visio-professional
Displaying and Setting Current ASPNET Assembly Version
https://ardalis.com/displaying-and-setting-current-aspnet-assembly-version
RXJS
https://docs.google.com/presentation/d/11oED-HvlTvwsZ3WpunEOO6to6vogo7LSVcX7mUNSTrA/preview?slide=id.g2caf3dbbe5_2_8
Material Color Picker
https://github.com/tiaguinho/mat-color-picker
Exposing Private Collection Properties to Entity Framework
https://ardalis.com/exposing-private-collection-properties-to-entity-framework
Angular performance checklist
https://github.com/mgechev/angular-performance-checklist
Learn flexbox
https://scrimba.com/g/gflexbox

rxjs - john papa
https://www.youtube.com/watch?v=JLZWJ7qY5jQ&feature=youtu.be
LOADING AN OBJECT FROM SQL SERVER USING DAPPER
https://aspnetmonsters.com/2018/01/2018-01-22-loading-an-object-graph-with-dapper/
How to Query JSON Data with SQL Server 2016
https://visualstudiomagazine.com/articles/2018/01/17/query-json.aspx
Options pattern in ASP.NET Core
https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options

Controlling our ASP.NET Core Serilog Log
https://www.carlrippon.com/controlling-our-asp-net-core-serilog-log/
Compile Time vs Runtime angular configuration
https://juristr.com/blog/2018/01/ng-app-runtime-config/
ng lint and tslint
Make sure you have tslint extension in the VS Code Extensions
You can also use the ng lint in angular cli projects 
https://github.com/mgechev/codelyzer 
Just go the path of the ClientApp folder and run ng lint as mentioned above to see the errors 
Ex. D:\MG\MG-Grp\Source\Release1\Jarvis\Web\Jarvis.Web\MG.Jarvis.Web\ClientApp>ng lint
Angular Material Sample
https://github.com/amcdnl/material-storybook
https://amcdnl.github.io/material-storybook/?knob-disabled=false&knob-vertical=false&selectedKind=Button%20Toggle&selectedStory=Basic&full=0&addons=1&stories=1&panelRight=0&addonPanel=storybook%2Factions%2Factions-panel
sql server in memory
https://blogs.msdn.microsoft.com/sqlcat/2016/10/26/how-bwin-is-using-sql-server-2016-in-memory-oltp-to-achieve-unprecedented-performance-and-scale/
NLog in asp.net core
https://ardalis.com/configure-nlog-to-log-application-specific-data
angular material and rxjs
https://medium.com/@juliapassynkova/material-cdk-overlay-with-rxjs-e6e4a7923229
custom angular material themes
https://blog.thoughtram.io/angular/2017/05/23/custom-themes-with-angular-material.html
.Net Task 
https://odetocode.com/blogs/scott/archive/2018/01/18/task-completedtask-and-task-result-tips.aspx
SQL Server database migration to SQL Database in the cloud
https://docs.microsoft.com/en-us/azure/sql-database/sql-database-cloud-migrate
RxJs Best practices for Angular
https://blog.strongbrew.io/rxjs-best-practices-in-angular/
Changing /Ignoring Asp.net Identity Tables
https://stackoverflow.com/questions/28948309/how-to-remove-dbo-aspnetuserclaims-and-dbo-aspnetuserlogins-tables-identityuser/28950804

Asp.net core service both xml and json
http://kristian.hellang.com/using-mvc-result-executors-in-middleware/
Transaction Support in Ef 2.0 (Will be fixed in 2.1)
https://docs.microsoft.com/en-us/ef/core/saving/transactions

Soft Deletes in Entity Framework
https://weblogs.asp.net/ricardoperes/soft-deletes-with-entity-framework-core-2
https://weblogs.asp.net/ricardoperes/soft-deletes-with-entity-framework-core-2-part-2
Account At a glance - Dan Wahlin ****
https://github.com/DanWahlin/AccountAtAGlance-ASPCore?platform=hootsuite
Dynamic Forms in angular
https://juristr.com/blog/2017/10/demystify-dynamic-angular-forms/
PWA using angular
https://medium.com/@ahsan.ayaz/creating-progressive-web-apps-with-angular-part-1-8f752b866f29?platform=hootsuite
Guid in SQl server primary key - ways to generate
http://microsoftprogrammers.jebarson.com/benchmarking-index-fragmentation-with-popular-sequential-guid-algorithms/
async await in asp.net the wrong way
https://exceptionnotfound.net/two-ways-to-do-async-await-in-asp-net-wrong-and-how-to-fix-them/

Github - Associated tools 
https://ardalis.com/github-spinoff-sites

Building a Cached Repository using the Strategy Design Pattern
https://ardalis.com/building-a-cachedrepository-via-strategy-pattern
how-to-make-git-forget-tracked-files-in-gitignore
https://ardalis.com/how-to-make-git-forget-tracked-files-in-gitignore

Angular Insights
http://www.clipcode.net/training/clipcode-source-tour.pdf

Visual Studio Toolbox: Building High Performance Extensions Parts 1 and 2
https://blogs.msdn.microsoft.com/robertgreen/2018/01/11/visual-studio-toolbox-building-high-performance-extensions-parts-1-and-2/
Date time in .net
https://docs.microsoft.com/en-us/dotnet/api/system.datetime?view=netframework-4.7.1
Running EF migrations
https://wildermuth.com/2018/01/10/Re-thinking-Running-Migrations-and-Seeding-in-ASP-NET-Core-2-0
Prefer Custom exceptions to Framework Exceptions
https://ardalis.com/prefer-custom-exceptions-to-framework-exceptions
Deploying angular
https://devchat.tv/adv-in-angular/aia-167-deploying-angular

RxJS — Reduce Angular app bundle size using lettable operators by Ashwin Sureshkumar
https://hackernoon.com/rxjs-reduce-bundle-size-using-lettable-operators-418307295e85
The Secret to Running EF Core 2.0 Migrations from a NET Core or NET Standard Class Library
http://thedatafarm.com/data-access/the-secret-to-running-ef-core-2-0-migrations-from-a-net-core-or-net-standard-class-library/
angular 5 template in vs 2017
https://neelbhatt40.wordpress.com/2017/12/21/create-angular-5-application-using-net-core-2-0-template-in-visual-studio-2017/
Serverless Doorbell — Ring.com and Azure Functions (Part 3)
https://medium.com/@jeffhollan/serverless-doorbell-ring-com-and-azure-functions-part-3-7e865f28a1f
7 Angular Tools That You Should Consider
http://blog.mgechev.com/2017/04/23/angular-tooling-codelyzer-angular-cli-ngrev/
Storing JSON documents in SQL Database
https://blogs.msdn.microsoft.com/sqlserverstorageengine/2017/12/19/storing-json-documents-in-sql-database/
Installing Additional App Templates for dotnet new
https://ardalis.com/installing-additional-app-templates-for-dotnet-new

Adding Attributes to Generated Classes
https://ardalis.com/adding-attributes-to-generated-classes
Reverse engineer angular app
https://github.com/mgechev/ngrev
Reverse Engineering Existing Databases in Entity Framework Core 2
https://wildermuth.com/2017/12/20/Reverse-Engineering-Existing-Databases-in-Entity-Framework-Core-2
Configuring ASPNET Core Apps with WebHostBuilder
https://ardalis.com/configuring-aspnet-core-apps-with-webhostbuilder
Simple Charting From Text
http://mailchi.mp/ardalis/dev-tip-1272449
Json to C# classes conversion in VS
https://www.matthewproctor.com/json-to-c-sharp-class-using-paste-special/
Rxjs ***
https://medium.com/@tomastrajan/practical-rxjs-in-the-wild-requests-with-concatmap-vs-mergemap-vs-forkjoin-11e5b2efe293

How to become master writing C# code
https://medium.com/@ardalis/how-to-become-master-writing-c-code-8f5153016687
Pushing Real-Time Data to an Angular Service using Web Sockets
https://blog.codewithdan.com/2017/11/07/pushing-real-time-data-to-an-angular-service-using-web-sockets/
Unit Test Naming Convention
https://ardalis.com/unit-test-naming-convention
Using in-memory databases for unit testing EF Core applications
http://www.thereformedprogrammer.net/using-in-memory-databases-for-unit-testing-ef-core-applications/
New REST Client Test Tool
https://insomnia.rest/?utm_content=bufferd23bb&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

Five RESTFul Web Design Patterns Implemented in ASP.NET Core 2.0 Part 4: Optimistic Concurrency
https://blog.jeremylikness.com/5-rest-api-designs-in-dot-net-core-4-8ac863e961e4?WT.mc_id=link-twitter-jeliknes
Recursive Tree using Angular + TYpescript
http://www.c-sharpcorner.com/article/recursive-tree-view-using-angular-2-and-typescript-till-nth-level-depth/

Easy Configuration Binding in ASP.NET Core - revisited
https://weblog.west-wind.com/posts/2017/Dec/12/Easy-Configuration-Binding-in-ASPNET-Core-revisited

Encapsulated Collections in Entity Framework Core
https://ardalis.com/encapsulated-collections-in-entity-framework-core

await vs return await
https://jakearchibald.com/2017/await-vs-return-vs-return-await/
Difference between array and map in javascript
https://codeburst.io/javascript-map-vs-foreach-f38111822c0f

Progressive web app in angular(PWA)
https://www.youtube.com/watch?v=wFjw0DM1ui4
Specifying API Routes in ASPNET Core
https://ardalis.com/specifying-api-routes-in-aspnet-core

Avoid lazy loading in Web Apps
https://ardalis.com/avoid-lazy-loading-entities-in-asp-net-applications

Adding multiple headersin httpclient - angular
https://stackoverflow.com/questions/44671112/angular-2-4-how-to-add-multiple-headers-to-http-post
this.httpClient.post(url, body, {
      headers: new HttpHeaders().set('Authorization', 'Bearer ' + this.getAuthAccessToken())
      .set('Content-Type', 'application/json') 
    })

Adding Migration Tools in VS 2017 - Enterprise Edition
Visual Studio Toolbox: Database DevOps with Redgate ReadyRoll

Testing ASP.NET Core MVC web apps in-memory
https://blogs.msdn.microsoft.com/webdev/2017/12/07/testing-asp-net-core-mvc-web-apps-in-memory/
Angular Gotchas
https://angular.io/guide/ngmodule-faq#q-why-bad
https://angular.io/guide/ngmodule-faq
https://angular.io/guide/ngmodule#no-shared-module-providers
https://angular.io/guide/ngmodule-faq#q-reimport
Angular 5.1 release 
https://blog.angular.io/angular-5-1-more-now-available-27d372f5eb4e
Testing in .Net Core using Nnit
https://docs.microsoft.com/en-us/dotnet/core/testing/?utm_content=buffer2192f&utm_medium=social&utm_source=twitter.com
Learning asp.net core from experts
Beginner - https://mva.microsoft.com/en-us/training-courses/aspnet-core-beginner-18153
Intermediate - https://mva.microsoft.com/en-us/training-courses/aspnet-core-intermediate-18154?l=Lr2Zz0beE_7111787171
Advanced - https://mva.microsoft.com/en-us/training-courses/aspnet-core-advanced-18155?l=Rw9sqs7dE_7011787171


.net core utilities for apps
https://www.hanselman.com/blog/WritingSmarterCrossplatformNETCoreAppsWithTheAPIAnalyzerAndWindowsCompatibilityPack.aspx
Logging in EF
https://ardalis.com/logging-in-entity-framework

Usefull asp.net core and angular links
https://www.one-tab.com/page/ZaBRdZZhTT2YxrFJzpIWHA
ASP.NET Core Gotchas – No. 1
https://www.stevejgordon.co.uk/asp-net-core-gotchas-number-1

Logging and Using Services in Startup in ASPNET Core Apps
https://ardalis.com/logging-and-using-services-in-startup-in-aspnet-core-apps
Linq Join with Lambda syntax
https://stackoverflow.com/questions/3217669/how-to-do-a-join-in-linq-to-sql-with-method-syntax
Debugging ASP Core on Linux with Visual Studio 2017
https://blogs.msdn.microsoft.com/premier_developer/2017/11/10/debugging-asp-core-on-linux-with-visual-studio-2017/?utm_source=t.co&utm_medium=referral
Favor Privileges over Role Checks
https://ardalis.com/favor-privileges-over-role-checks

Working around the lack of dynamic DbProviderFactory loading in .NET Core
https://weblog.west-wind.com/posts/2017/Nov/27/Working-around-the-lack-of-dynamic-DbProviderFactory-loading-in-NET-Core
CRUD operations in Angular with ASP.NET Core and HATEOAS
https://offering.solutions/blog/articles/2017/11/29/crud-operations-angular-with-aspnetcore-hateoas/?utm_content=bufferdd29b&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer
JavaScript Date Tips
https://ardalis.com/javascript-date-tips

Nullable reference
https://blogs.msdn.microsoft.com/dotnet/2017/11/15/nullable-reference-types-in-csharp/

Introducing Nullable Reference Types in C#
https://blogs.msdn.microsoft.com/dotnet/2017/11/15/nullable-reference-types-in-csharp/
Find Debug Assemblies using Glimpse
https://ardalis.com/find-debug-assemblies-using-glimpse
Configuring HTTPS in ASP.NET Core across different platforms
https://blogs.msdn.microsoft.com/webdev/2017/11/29/configuring-https-in-asp-net-core-across-different-platforms/
ASp.net core by dino esposito *****
https://github.com/despos/ProgCore


asp.net core intermediate -- https://mva.microsoft.com/en-US/training-courses/aspnet-core-intermediate-18154?l=Lr2Zz0beE_7111787171
EF Core power tools
https://marketplace.visualstudio.com/items?itemName=ErikEJ.EFCorePowerTools
Automate Testing and Running Apps with dotnet watch
https://ardalis.com/automate-testing-and-running-apps-with-dotnet-watch
John Papa - Key note on Angular
https://visualstudiomagazine.com/articles/2017/11/20/deploy-angular-app.aspx

Choosing Javascript Library
https://blog.codewithdan.com/2017/11/24/choosing-the-right-javascript-library-framework-for-your-application/
Group Your Constants and Enums
https://ardalis.com/group-your-constants-and-enums
Schemas in EFCore
http://www.learnentityframeworkcore.com/configuration/data-annotation-attributes/table-attribute
EF core 2.0
https://channel9.msdn.com/Events/Connect/2017/E116

Creating and trusting a self-signed certificate on Linux for use in Kestrel and ASP.NET Core
https://andrewlock.net/creating-and-trusting-a-self-signed-certificate-on-linux-for-use-in-kestrel-and-asp-net-core/?utm_content=bufferd4b43&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

The State of C# - Filip Ekberg
https://vimeo.com/243227675


Auditing in Efcore and Sql Server
http://blog.bennymichielsen.be/2017/11/21/auditing-with-ef-core-and-sql-server-part-2-triggers-and-sp_set_session_context/

Background tasks in .net core 2.0
https://blogs.msdn.microsoft.com/cesardelatorre/2017/11/18/implementing-background-tasks-in-microservices-with-ihostedservice-and-the-backgroundservice-class-net-core-2-x/
static code analysys
https://ardalis.com/static-code-analysis-and-quality-metrics
C# 7.2 - nderstanding span
https://channel9.msdn.com/Events/Connect/2017/T125?utm_source=jeliknes&utm_medium=twitter&WT.mc_id=link-twitter-jeliknes
Prime NG 5.0 angular components
https://www.primefaces.org/primeng-5-0-0-released/
vs2017 improving load times
https://blogs.msdn.microsoft.com/visualstudio/2017/11/20/large-c-and-vb-solutions-load-significantly-faster-in-15-5-update/?utm_content=buffer1d745&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

Angular and CLI - Dev Intersection - Rick Starwl ****
https://weblog.west-wind.com/posts/2017/Nov/08/Dev-Intersection-2017-Session-Slides-and-Samples-Posted


Configuration in asp.net core 2.0
https://andrewlock.net/how-to-use-the-ioptions-pattern-for-configuration-in-asp-net-core-rc2/
https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration?tabs=basicconfiguration

C# 7 new features - Filip Ekberg
https://github.com/fekberg/What-is-New-in-CSharp
Visual Studio 2017 Features
https://channel9.msdn.com/Events/Connect/2017/T217
Angular 5 performance
http://blog.mgechev.com/2017/11/11/faster-angular-applications-onpush-change-detection-immutable-part-1/
Angular 5 snippets for Code - John Papa
https://marketplace.visualstudio.com/items?itemName=johnpapa.Angular2
Converting Int to String in C#
https://www.youtube.com/watch?v=sBYfIpECQec

Creating Dialogs with Angular Material
https://blog.thoughtram.io/angular/2017/11/13/easy-dialogs-with-angular-material.html

Angular cli schema file to see things you can control in angular cli
https://github.com/angular/angular-cli/blob/master/packages/@angular/cli/lib/config/schema.json#L501


Building the Object Model You Want with Entity Framework
https://visualstudiomagazine.com/articles/2017/10/01/entity-framework.aspx
angular connect 2017 ***
https://www.youtube.com/watch?v=Rt38N-Uek0s&feature=youtu.be&t=4677

EF Core 2.0
https://channel9.msdn.com/Events/DEVintersection/DEVintersection-2017-Las-Vegas/GB002
Elastic Search Kibana in .net core
https://carlos.mendible.com/2017/05/30/start_with_elasticsearch_kibana_and_aspnet_core/

Real World Design Patterns(***Steve ardalis)
https://www.youtube.com/watch?v=MpRQcCVZu14

Dependency Injection - Miguel Castro
https://channel9.msdn.com/Shows/Visual-Studio-Toolbox/Dependency-Injection
Dev Intersection videos ***
https://channel9.msdn.com/Events/DEVintersection/DEVintersection-2017-Las-Vegas/GB006

angular material
https://github.com/DevVersion/ac-material-workshop
Identity 4 localization
https://damienbod.com/2017/11/06/identityserver4-localization-with-the-oidc-implicit-flow/
Multiple Projects in Visual Studio
https://ardalis.com/how-to-start-multiple-projects-in-visual-studio

Core 2.0 performance
https://www.ageofascent.com/2017/11/05/perfromance-dotnet-core-2-corestart-conference/
UNit TEstting in asp.net core 
https://docs.microsoft.com/en-us/dotnet/core/testing/unit-testing-with-dotnet-test


gitignore
https://ardalis.com/how-to-make-git-forget-tracked-files-in-gitignore
C# 7.1
https://blogs.msdn.microsoft.com/dotnet/2017/10/31/welcome-to-c-7-1/
Dev Intersection 2017 - Check in youtube


Localization in asp.net core
https://damienbod.com/2017/11/01/shared-localization-in-asp-net-core-mvc/

Introducing API Analyzer
https://blogs.msdn.microsoft.com/dotnet/2017/10/31/introducing-api-analyzer/

https://www.asp.net/


Sharing Configuration in ASP.NET Core SPA Scenarios
https://blogs.msdn.microsoft.com/webdev/2017/10/27/sharing-configuration-in-asp-net-core-spa-scenarios/?utm_content=buffer18494&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

Registering Open Generics in ASPNET Core Dependency Injection
https://ardalis.com/registering-open-generics-in-aspnet-core-dependency-injection

Angular Mix -https://www.youtube.com/watch?v=rKbY1t39dHU&feature=youtu.be
Angular Dynamic Component Loader
https://angular.io/guide/dynamic-component-loader

Code Coverage in .net core (Ref ->Donovan Brown Twitter)
https://github.com/Microsoft/vstest-docs/blob/master/docs/analyze.md

Avoid Using Domiain models in API -- Ardalis
https://ardalis.com/your-api-and-view-models-should-not-reference-domain-models


What's New in Entity Framework Core 2.0
Entity Framework Core String Interpolation FromSql ***Ardalis

https://channel9.msdn.com/Events/dotnetConf/2017/T221?WT.mc_id=dlvr_twitter_ch9
Testing Logging in ASPNET Core
https://ardalis.com/testing-logging-in-aspnet-core

.NET Core Performance Profiling with Intel® VTune™ Amplifier 2018
https://blogs.msdn.microsoft.com/dotnet/2017/10/23/net-core-performance-profiling-with-intel-vtune-amplifier-2018/

Implementing Custom Policies in asp.net core
https://damienbod.com/2017/10/23/implementing-custom-policies-in-asp-net-core-using-the-httpcontext/


Live coding in interview via skype
https://www.skype.com/en/interviews/

Usefull Design Patterns
https://app.pluralsight.com/library/courses/patterns-library/table-of-contents?utm_medium=affiliate&utm_source=1018224
asp.net core caching
https://rehansaeed.com/asp-net-core-caching-in-practice/

Referencing Common Values Between Apps/Projects
https://ardalis.com/referencing-common-values-between-appsprojects

Querying JSON Data in SQL Server 2016
https://visualstudiomagazine.com/articles/2017/10/01/querying-json.aspx

HTML Editor * Scott Hanselman
https://docs.ckeditor.com/ckeditor5/latest/examples/builds/classic-editor.html

Entity Framework Power Tools
https://channel9.msdn.com/Shows/Visual-Studio-Toolbox/Entity-Framework-Power-Tools

Azure for free
https://blogs.msdn.microsoft.com/dotnet/2017/10/19/experiment-with-azure-for-free/
EFCore documentation ****
https://docs.microsoft.com/en-us/ef/#pivot=efcore
https://msdn.microsoft.com/en-us/data/jj591583#relationships
https://github.com/aspnet/EntityFramework.Docs/tree/master/samples/core
https://github.com/julielerman/AngularMix2017
Repository and UOW implementation in EFCore
https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/advanced
https://docs.microsoft.com/en-us/aspnet/mvc/overview/older-versions/getting-started-with-ef-5-using-mvc-4/implementing-the-repository-and-unit-of-work-patterns-in-an-asp-net-mvc-application

Basic authentication in asp.net core 2
https://github.com/blowdart/idunno.Authentication
IdentityServer 4 Architecture
http://benjii.me/2017/10/identity-server-4-solution-architecture/

Css tools for VS 2017 Update 5
http://vsixgallery.com/extension/0020efc9-e999-4e6f-a2b6-604127f480bc/

Automate Testing and Running Apps with dotnet watch
https://ardalis.com/automate-testing-and-running-apps-with-dotnet-watch

Installing Additional App Templates for dotnet new
https://ardalis.com/installing-additional-app-templates-for-dotnet-new

SECURING AN ANGULAR SIGNALR CLIENT USING JWT TOKENS WITH ASP.NET CORE AND IDENTITYSERVER4
https://damienbod.com/2017/10/16/securing-an-angular-signalr-client-using-jwt-tokens-with-asp-net-core-and-identityserver4/

Angular Mix Videos
https://blog.angular.io/the-angular-team-at-angularmix-2d56fd7fde65

Pass ASP.NET Core Appsettings Values to Angular
https://elanderson.net/2017/10/pass-asp-net-core-appsettings-values-to-angular/

.Net Architecture
https://www.microsoft.com/net/learn/architecture

EF Core Power Tools
https://marketplace.visualstudio.com/items?itemName=ErikEJ.EFCorePowerTools

Making Payments on the Web
https://channel9.msdn.com/Events/WebPlatformSummit/Microsoft-Edge-Web-Summit-2017/ES09

.Net core continuous integration on Linux
http://www.codewrecks.com/blog/index.php/2017/09/30/dotnetcore-ci-linux-and-vsts/
How to Manage Solution Projects using dotnet CLI
https://ardalis.com/how-to-manage-solution-projects-using-dotnet-cli

Angular Mix ***
https://www.youtube.com/channel/UCnUpEUN4V3iJxoUximdr6Nw

Angular CDK
https://www.youtube.com/watch?v=kYDLlfpTLEA

Angular PWA
http://slides.com/webmax/pwa-angularmix#/
https://github.com/webmaxru/pwatter/

Json and EfCore
https://www.codeproject.com/Articles/1166099/Entity-Framework-Storing-complex-properties-as-JSO
Sql server and json data
https://msdn.microsoft.com/en-us/magazine/mt797647.aspx
SQl Management Studio Version 17.3
https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms


Angular Material 
https://github.com/jelbourn/mix17-cdk-demo
Git and Visual Studio 2017 
https://blogs.msdn.microsoft.com/kenakamu/2017/09/29/git-and-visual-studio-2017-part-3/

Self-issuing an IdentityServer4 token in an IdentityServer4 service
https://www.strathweb.com/2017/10/self-issuing-an-identityserver4-token-in-an-identityserver4-service/

Token based authentication in asp.net core 
https://dotnetthoughts.net/token-based-authentication-in-aspnet-core/?utm_content=buffer776a1&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer
Identity Server configruation
https://leastprivilege.com/2017/10/09/new-in-identityserver4-v2-simplified-configuration-behind-load-balancers-or-reverse-proxies/
Identity Server upgrading to 2.1 ***
https://elanderson.net/2018/02/identity-server-migration-to-version-2-1-and-angular-http-changes/
unit test ways
https://ardalis.com/unit-test-naming-convention
.Net core and .Net standard
https://t.co/0sfu8Li1Ph
Using Git repository with VSTS
https://blogs.msdn.microsoft.com/kenakamu/2017/09/28/git-and-visual-studio-2017-part-1/
Code command cheat sheet
https://code.visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf

Free VSTS Git Repositories
https://www.visualstudio.com/team-services/git/free-private-git-repo/
VSTS in microsoft
https://www.youtube.com/watch?v=-LvCJpnNljU
Free public apis for web development - TOdd MOtto
https://github.com/toddmotto/public-apis

Dynamic forms in angular
https://juristr.com/blog/2017/10/demystify-dynamic-angular-forms/

Encapsulated Collections in Entity Framework Core - Steve Ardalis
https://ardalis.com/encapsulated-collections-in-entity-framework-core

EF Core logging
https://blogs.msdn.microsoft.com/dbrowne/2017/09/22/simple-logging-for-ef-core/


Plural Sight code for upgraded to asp.net core 2.0 for  Building an Enterprise Application with ASP.NET Core MVC 
https://github.com/GillCleeren/BethanysPieShop

json to typescript -useful
http://json2ts.com/

Creating self signed certificate in linux
https://andrewlock.net/creating-and-trusting-a-self-signed-certificate-on-linux-for-use-in-kestrel-and-asp-net-core/?utm_content=buffer8f2fb&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer


Complete EF core documentation
https://docs.microsoft.com/en-us/dotnet/api/?view=efcore-2.0&utm_source=t.co&utm_medium=referral

Swagger and Swashbuckle with asp.net core 2
https://elanderson.net/2017/10/swagger-and-swashbuckle-with-asp-net-core-2/


Entity Framework Core power tools 
https://marketplace.visualstudio.com/items?itemName=ErikEJ.EFCorePowerTools

Angular and .net core -- Ed Char
https://msdn.microsoft.com/en-us/magazine/mt784665.aspx
https://channel9.msdn.com/Shows/Visual-Studio-Toolbox/Angular-and-NET-Core?WT.mc_id=dlvr_twitter_ch9


Trackable entities for EF core
https://blog.tonysneed.com/2017/10/01/trackable-entities-for-ef-core/


Education Apps
https://techcrunch.com/2017/09/30/apps-for-helping-with-homework/


Building Scheduled task in .net core 2.0
https://blog.maartenballiauw.be/post/2017/08/01/building-a-scheduled-cache-updater-in-aspnet-core-2.html
Unit Testing in asp.net core 2.0
http://asp.net-hacker.rocks/2017/09/27/testing-aspnetcore.html?utm_source=feedburner&utm_medium=twitter&utm_campaign=Feed%3A+jgutsch+%28ASP.NET+Hacker%29

EntityFramework Core – Add an implementation of IDesignTimeDbContextFactory - Multiple Db Contexts
https://codingblast.com/entityframework-core-add-implementation-idesigntimedbcontextfactory-multiple-dbcontexts/

How to List All Services Available to an ASP.NET Core App
https://ardalis.com/how-to-list-all-services-available-to-an-asp-net-core-app
Devops quickly
https://www.youtube.com/watch?v=Y2QeKXQ9hao&feature=youtu.be&list=PLqp1ZOYYUSd8-cLwZrfdGtkSgVVJLhRra

angular 4 with .net core 2
https://channel9.msdn.com/Shows/Visual-Studio-Toolbox/Angular-and-NET-Core?WT.mc_id=dlvr_twitter_ch9

Entity Framework core 2.0
https://channel9.msdn.com/Events/dotnetConf/2017/T221
https://github.com/anpete/efdemos/
AUTO REDIRECT TO AN STS SERVER IN AN ANGULAR APP USING OIDC IMPLICIT FLOW
https://damienbod.com/2017/09/26/auto-redirect-to-an-sts-server-in-an-angular-app-using-oidc-implicit-flow/

Adding Skype to your web sites
https://devblog.skype.com/blogs/2017/09/18/skype-web-control-2/

asp.net core class libraries
https://weblog.west-wind.com/posts/2017/Sep/26/A-few-notes-on-creating-Class-Libraries-for-ASPNET-Core

EF core power tools
https://github.com/ErikEJ/SqlCeToolbox/wiki/EF-Core-Power-Tools

angular 5 and angular 2. sample
https://github.com/tomastrajan/angular-ngrx-material-starter


asp.net core 2 great speakers dotnet conf
https://channel9.msdn.com/Events/dotnetConf/2017?sort=status&direction=desc
In relation to security above
https://channel9.msdn.com/Events/dotnetConf/2017/T324
and its code is https://github.com/blowdart/IgniteDotNetConf


Asp.net Core 2 Security
https://channel9.msdn.com/Events/dotnetConf/2017/T324
EF core performance with queries
https://cmatskas.com/improve-ef-core-performance-with-compiled-queries/

Security in  asp.net core 2 
https://channel9.msdn.com/Events/NDC/NDC-Oslo-2017/BRK08
Css Grid - MS
https://channel9.msdn.com/Events/WebPlatformSummit/Microsoft-Edge-Web-Summit-2017/ES08
Markdown MOnster - Rick Strawl
https://github.com/RickStrahl/MarkdownMonster/blob/master/Changelog.md
Angular Cli 
https://blog.angular.io/the-past-present-and-future-of-the-angular-cli-13cf55e455f8


Signal R in asp.net core 2 by ajden towfeek
https://www.youtube.com/watch?v=R3UJjSAH6bM&feature=youtu.be

Angular Connect
https://www.youtube.com/channel/UCzrskTiT_ObAk3xBkVxMz5g/feed

identity Server 2.0 -- Videos ****
https://www.youtube.com/watch?v=TZzFPhVkzo4&index=2&list=PLhDWkstY_bLCaweW8IdHThFvNl_HAnuVh  ***
https://vimeo.com/254635632

identity 4 templates for .net core
https://github.com/BenjaminAbt/Samples.AspNetCore-IdentityServer4
https://leastprivilege.com/2017/11/22/updated-templates-for-identityserver4/   ****
https://leastprivilege.com/2017/10/28/templates-for-identityserver4-v2/ ****
https://leastprivilege.com/2017/04/12/dotnet-new-templates-for-identityserver4/
identity server with .net core 2.0 documentation
https://media.readthedocs.org/pdf/identityserver4/release/identityserver4.pdf
https://speakerdeck.com/leastprivilege/unifying-authentication-and-delegated-api-access-with-openid-connect-and-oauth2
identity server 4 samples
https://damienbod.com/2018/02/02/securing-an-asp-net-core-mvc-application-which-uses-a-secure-api/
Logging Out -- Scott hansaleman + Brock Allen MVA - 3rd video - http://benjii.me/2016/04/single-sign-out-logout-identity-server-4/(Dont refer ben Cull of above for this)
https://leastprivilege.com/2018/01/17/ndc-london-2018-identityserver-update/
https://github.com/IdentityServer/IdentityServer4.Samples/tree/release/Clients/src/MvcHybridBackChannel



https://blogs.msdn.microsoft.com/webdev/2017/01/23/asp-net-core-authentication-with-identityserver4/
and the sample msdn sample for the above
https://github.com/mjrousos/IdentityServer4Authentication
MIssing Claims in Identity Server 4 -- Lease Provilege ***
https://leastprivilege.com/2017/11/15/missing-claims-in-the-asp-net-core-2-openid-connect-handler/
Identity Server with Asp.net Identity
https://github.com/IdentityServer/IdentityServer4.Samples/tree/release/Quickstarts/6_AspNetIdentity
https://github.com/damienbod/AspNet5IdentityServerAngularImplicitFlow
https://www.scottbrady91.com/Identity-Server/Getting-Started-with-IdentityServer-4
https://www.scottbrady91.com/OpenID-Connect/Silent-Refresh-Refreshing-Access-Tokens-when-using-the-Implicit-Flow
https://github.com/scottbrady91/IdentityServer4-Example -- UPdated to use .net core 2.0
https://github.com/fhrn71/IdentityServer4Demo -- KevinDocx pluralsight course update..
https://github.com/robisim74/angular-openid-connect-php
https://github.com/FabianGosebrink/ASPNET-ASPNETCore-Angular-Webpack?utm_content=buffer393e6&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer 
https://elanderson.net/2017/10/identity-server-deploy-to-azure/
https://github.com/IdentityServer/IdentityServer4.Samples

Identity Server 4 with asp.net core 2 sample
https://github.com/elanderson/Angular-Core-IdentityServer
https://github.com/damienbod/AspNetCoreMvcAngular
https://elanderson.net/2017/09/identity-server-api-migration-to-asp-net-core-2/
https://github.com/BenjaminAbt/Samples.AspNetCore-IdentityServer4
https://speakerdeck.com/leastprivilege/asp-dot-net-core-2-security-overview
https://github.com/BenjaminAbt/Samples.AspNetCore-IdentityServer4

asp.net core production debugging
https://msdn.microsoft.com/en-us/magazine/mt842510


styling angular components
https://egghead.io/courses/understand-how-to-style-angular-components?utm_content=buffer6c1ed&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

Git plugin in VS code -- Scott Hanselman
https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens

PWA slides
http://slides.com/webmax/serviceworker-javazone

Guide to flexbox
https://medium.freecodecamp.org/the-ultimate-guide-to-flexbox-learning-through-examples-8c90248d4676

ef core 2.0 and DDD
https://msdn.microsoft.com/en-us/magazine/mt842503?utm_source=t.co&utm_medium=referral

asp.net core 2
https://www.kevindockx.com/asp-net-core-2-0-update-building-your-first-api-with-asp-net-core/

Identity Server + angular + asp.net core
https://www.youtube.com/watch?v=3rtq8M1s95c
https://www.youtube.com/watch?v=5OUQZAvxZuA&t=408s
https://mva.microsoft.com/en-US/training-courses/introduction-to-identityserver-for-aspnet-core-17945?l=oygMZtBPE_5806218965
https://www.slideshare.net/ScottBrady44/modern-authentication-for-aspnet-core-with-identity-server-4-progressive-net-tutorials-2017-79990998
https://github.com/damienbod/AspNet5IdentityServerAngularImplicitFlow
https://www.youtube.com/watch?v=eF2myGRT8bo
https://www.youtube.com/watch?v=YXdJ2HLAOdE
https://damienbod.com/2016/10/01/identityserver4-webapi-and-angular2-in-a-single-asp-net-core-project/

https://github.com/scottbrady91/Talks ***Scott Brady
https://github.com/scottbrady91/Angular4-OidcClientJs-Example ** Scott Brady
Debugging .net core - at tie 52 mins
https://www.youtube.com/watch?v=yt8lqei9xyg

https://www.youtube.com/watch?v=vjf93dITIjw

Identity Samples
https://github.com/IdentityServer/IdentityServer4.Samples
https://speakerdeck.com/leastprivilege/asp-dot-net-core-and-mvc-2-security-overview
https://github.com/leastprivilege/AspNetCoreSecuritySamples

DAn wahlin website
https://flipboard.com/@dwahlin

Creating Progressive Web Apps Using Angular
http://moduscreate.com/creating-progressive-web-apps-using-angular/

Photo Gallery using asp.net core
https://github.com/madskristensen/PhotoGallery


education reference
https://medium.com/@SamLee_509/how-to-learn-without-a-teacher-a5c5caedc05f
azure deployment of asp.net core webapp with Sql Server
https://docs.microsoft.com/en-us/azure/app-service-web/app-service-web-tutorial-dotnet-sqldatabase
 
angular 2 security  with .net core 2.0
http://lightswitchhelpwebsite.com/Blog/tabid/61/EntryId/4312/An-Angular-4-DotNetCore-2-0-Example-With-Application-Shell-and-Authentication.aspx

Usefull link for angular and .net core 
https://damienbod.com/

asp.net core 2.0 docs and samples
https://docs.microsoft.com/en-us/aspnet/core/
Good Site on azure
https://www.azurebarry.com/
Latest Azure services details
http://www.azure-overview.com/

.net core 2.0
https://blogs.msdn.microsoft.com/dotnet/2017/08/14/announcing-net-core-2-0/

Using .NET Core 2.0 in Visual Studio Code
https://code.visualstudio.com/docs/other/dotnet

Migrating .Net core 1.x to .net core 2.0
https://docs.microsoft.com/en-us/aspnet/core/migration/1x-to-2x/

PWAs with the Angular CLI
https://medium.com/@amcdnl/service-worker-pwas-with-the-angular-cli-98a8f16d62d6

Create icons https://thenounproject.com/ -- Details in 
https://medium.com/samsung-internet-dev/a-beginners-guide-to-making-progressive-web-apps-beb56224948e

How to get over Stage Fright
https://channel9.msdn.com/Shows/Answers-from-James/How-to-Control-Stage-Fright

Use Class Library in .net core 
https://docs.microsoft.com/en-us/dotnet/csharp/getting-started/library-with-visual-studio

Bootstrap Glyph icons
https://www.w3schools.com/icons/bootstrap_icons_glyphicons.asp

Getting started with Angular Material 2
https://loiane.com/2017/07/getting-started-with-angular-material-2

Free Pictures/images
https://pixabay.com/
https://www.fotolia.com


Lazy loading angular modules in asp.net core
http://fiyazhasan.me/lazy-loading-ngmodules-in-asp-net-core-angularspa/

PWA
https://medium.com/@amcdnl/service-worker-pwas-with-the-angular-cli-98a8f16d62d6
The code link for the above is at https://github.com/alxhub/io17

Cloud deployment platform - https://zeit.co
Guide to Progressive Web Apps
https://medium.com/samsung-internet-dev/a-beginners-guide-to-making-progressive-web-apps-beb56224948e


Microsoft Architecture Guide
https://www.microsoft.com/net/learn/architecture

Create a private repo using git and VSTS
https://java.visualstudio.com/Docs/gettingstarted/creategitrepo
Future of .net core
https://channel9.msdn.com/events/NDC/NDC-Oslo-2017/BRK06

angular videos
https://www.youtube.com/user/ngconfvideos/videos
angular material 2 demo by google
https://github.com/EladBezalel/material2-start

7 tools to consider for angular 
http://blog.mgechev.com/2017/04/23/angular-tooling-codelyzer-angular-cli-ngrev/
sql express and sql management studio download link
https://www.hanselman.com/blog/DownloadSQLServerExpress.aspx

Usefull tool for checking the app size of angular application - Reference PS - Angular CLi by John Papa
npm install source-map-explorer --save -dev
and use it as below example for the build files generated in the dist folder
D:\MyProjects\clitest\node_modules\.bin>source-map-explorer ../../dist/VENDOR.bundle.js



.Net core 2.0 & Angular 4  
https://weblog.west-wind.com/posts/2017/May/15/Upgrading-to-NET-Core-20-Preview
The above is example of using Silos of SPA. 
.Net core - Scott Hanselman
https://channel9.msdn.com/Events/Build/2017/B8048
Angular unit testing - Ward Bell
https://www.youtube.com/watch?v=kx8U7Pl41lw

Essential Angular - VS Code extensions
https://johnpapa.net/essential-angular-vs-code-extensions/
In the above it also installs the JSON to TS extension . Copy your json response to a ts file .Select all and then do a 
Ctrl + Alt + S to generate the correspoding interface.


Sample of how to write async tests in Jasmine sample code using Spies here 
// UserService Dep
    let userServiceDep:UserServiceWithDep,mockUserRepository;
 beforeEach(()=>{
 mockUserRepository = jasmine.createSpyObj('mockUserRepository',['getCityForcastAsync']);

    userServiceDep = new UserServiceWithDep(mockUserRepository);
}
 it('It should return async city weather by using mock respository',
        done =>{
             mockUserRepository.getCityForcastAsync.and.returnValue(Promise.resolve({"name":"Pune"}));
            userServiceDep.getCityWeather().then(r=>{
            console.log(r);
            expect(mockUserRepository.getCityForcastAsync).toHaveBeenCalled();
            //expect(mockUserRepository.getCityForcastAsync).not.toHaveBeenCalled();
            expect(r.name).toBe('Pune');
            done();
            });
            
        });

Sample of how to write async tests in Jasmine sample code here
  it('It should return async city weather',done=>{
            userService.getCityWeather().then(r=>{
                console.log(r);
                expect(r).toBeDefined();
                expect(r.name).toBe('Hyderabad');
                done();
            });
        });
and for the above the reference is
http://stackoverflow.com/questions/34469116/expect-was-used-when-there-was-no-current-spec-this-could-be-because-an-async

Debugging in Karma
debugging the spec files in karma
when the karma browser is up -- click the Debug button and then whe it opens in the new window clik ctrl+ P to open
the file to debug.

async await in Js
https://egghead.io/lessons/javascript-call-an-asynchronous-function-in-a-promise-chain
https://www.youtube.com/watch?v=d0LvfuyN50Q
https://www.youtube.com/watch?v=iU7MAe2Ap2w

Browser compatibility features check 
http://kangax.github.io/compat-table/


Enable Enitity Framework Core migrations from separate assembly
http://fiyazhasan.me/enable-entity-framework-core-migrations-from-separate-assembly/

Free Weather info 
http://openweathermap.org

Sample in  PS - Modern Asynchronous JavaScript - ES2018 Async/Await and Other Generator Control Flow Libraries

Debugging a asp.net core SPA application from VS 2017 editor
Click the IIS Express > on the editor as mentioned in the below link
https://docs.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/start-mvc

SPA TEmplate - Steve Sanderson
https://blogs.msdn.microsoft.com/webdev/2017/02/14/building-single-page-applications-on-asp-net-core-with-javascriptservices/

Using latest Visual Studio 2017 for .net core and angular 2 using the links mentioned 
https://mva.microsoft.com/liveevents/visual-studio-2017-launch-and-20th-anniversary-event-web-development

https://channel9.msdn.com/Events/Visual-Studio/Visual-Studio-2017-Launch/WEB-101
https://channel9.msdn.com/Events/Visual-Studio/Visual-Studio-2017-Launch/WEB-103
https://channel9.msdn.com/Events/Visual-Studio/Visual-Studio-2017-Launch/WEB-106

School App reference
http://in.bettermarks.com/

Angular Security
https://itunes.apple.com/in/podcast/adventures-in-angular/id907361052?mt=2&ign-mpt=uo%3D4
Flexbox
https://medium.freecodecamp.com/even-more-about-how-flexbox-works-explained-in-big-colorful-animated-gifs-a5a74812b053#.om2u3oy2d
MIcroservices
https://msdn.microsoft.com/en-us/magazine/mt595752.aspx

angular and security
https://devchat.tv/adv-in-angular/aia-131-security-and-angular-with-brian-clark
Steps to use hammerjs in angular 2 with material
https://material.angular.io/guide/getting-started
Identity server 4 and asp.net core
https://vimeo.com/204141878
Angular 2 testing guide
https://medium.com/google-developer-experts/angular-2-testing-guide-a485b6cb1ef0#.bu1nhxiyo

Angular 2 and asp.net core - Rick Strahl
https://weblog.west-wind.com/posts/2017/May/15/Upgrading-to-NET-Core-20-Preview
https://github.com/RickStrahl/AlbumViewerVNext
https://weblog.west-wind.com/posts/2017/Mar/31/Updating-my-AlbumViewer-Sample-to-ASPNET-Core-11-and-Angular-4
See the last para in the above for having a single website with both Client and Server


SPA in angular - Steve Sanderson
https://blogs.msdn.microsoft.com/webdev/2017/02/14/building-single-page-applications-on-asp-net-core-with-javascriptservices/

Printing pdf from asp.net - Dino
https://www.simple-talk.com/dotnet/asp-net/printing-asp-net-mvc/

Microsoft Visual Studio 2017 Installer Projects
https://marketplace.visualstudio.com/items?itemName=VisualStudioProductTeam.MicrosoftVisualStudio2017InstallerProjects

2017 - most innovative companies - education
https://www.fastcompany.com/most-innovative-companies/2017/sectors/education

Scalable Angular 2 Application Architecture
https://www.youtube.com/watch?v=r9D5JeVClBs

10 angular and typescript projects - Dan Wahlin
https://blog.codewithdan.com/2017/02/08/10-angular-and-typescript-projects-to-take-you-from-zero-to-hero/

Testing SSL in ASP.NET Core
https://wildermuth.com/2016/10/26/Testing-SSL-in-ASP-NET-Core

The .NET Language Strategy
https://blogs.msdn.microsoft.com/dotnet/2017/02/01/the-net-language-strategy/

logging in asp.net core
https://andrewlock.net/logging-using-diagnosticsource-in-asp-net-core/?utm_content=buffer6d33c&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

microservices in .net core http://www.strathweb.com/2017/01/building-microservices-with-asp-net-core-without-mvc/ 
asp.net core series - scott hanselman
http://www.hanselman.com/blog/ThreeFREETrainingCoursesOnASPNETCoreFromMicrosoftVirtualAcademy.aspx

angular testing
https://blog.nrwl.io/essential-angular-testing-192315f8be9b#.p90rvrbkr

updating to core 1,1
http://wildermuth.com/2017/01/11/Updating-WilderBlog-to-ASPNETCore-1-1?utm_content=bufferee2b5&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

view components
http://andrewlock.net/an-introduction-to-viewcomponents-a-login-status-view-component/?utm_content=bufferadd38&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

.net core and vs 2017
.net core magazine - rick stral
http://www.codemag.com/Magazine/Issue/5ea99ef6-fff5-49cc-98d3-8c63942c4a27

.net core https://channel9.msdn.com/Shows/On-NET/Steve-Smith   - ardalis
aspnet core and ng2
http://developer.telerik.com/products/kendo-ui/single-project-full-stack-angular/
Use the mssql extension for Visual Studio Code
https://docs.microsoft.com/en-us/sql/linux/sql-server-linux-develop-use-vscode

angular .net rocks
http://www.dotnetrocks.com/default.aspx?ShowNum=1391

ng 2 asp.net core - ed
http://edcharbeneau.com/


angular 2 with yeoman
https://channel9.msdn.com/Blogs/MVP-VisualStudio-Dev/yeoman-generator-start-angular?wt.mc_id=DX_877210&utm_source=t.co&utm_medium=referral
ASP.Net Core 1.1 - Getting Started Tutorial
http://www.dotnetcurry.com/aspnet/1329/aspnet-core-11-what-is-new
Exposing Private Collection Properties to Entity Framework
http://ardalis.com/exposing-private-collection-properties-to-entity-framework

CREATING AN ASP.NET CORE 1.1 VS2017 DOCKER APPLICATION
https://damienbod.com/2016/12/24/creating-an-asp-net-core-1-1-vs2017-docker-application/

database continuos deployment
https://t.co/VyUeRL2Pfm
Continuos integration
https://blogs.msdn.microsoft.com/allthingscontainer/2016/12/17/my-take-on-an-azure-open-source-cross-platform-devops-toolkit/

angular 2 ui library - https://www.youtube.com/watch?v=6_i2Xi7Dluc

angular 2 testing - Julie - https://github.com/juliemr/angularconnect-2016
Identity and authorization - Dominic
https://leastprivilege.com/2016/12/16/identity-vs-permissions/

Security in asp.net core
http://www.dotnetrocks.com/default.aspx?ShowNum=1384
angular 2 , asp.net core --
 http://angularfirst.com/your-first-angular-2-asp-net-core-project-in-visual-studio-code-part-4/
einsteing riddle q
http://qz.com/863349/the-single-best-interview-question-for-pretty-much-any-job-in-tech/

angular 2 with angular material
https://github.com/manekinekko/pichat

Testing angular 2 
https://www.google.co.in/url?sa=t&rct=j&q=&esrc=s&source=web&cd=4&cad=rja&uact=8&ved=0ahUKEwiM9ZnanfjQAhUDTY8KHV2mC5oQtwIIKzAD&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3Df493Xf0F2yU&usg=AFQjCNHYNAojWn8VnE1EEtC6ppM6mIK2tA&sig2=HL_rTOzt1WKJinvk_vh5Fg&bvm=bv.142059868,d.c2I

.net core and .net standard
https://toddmotto.com/angular-2-forms-template-driven

angular 2 forms - todd motto
https://toddmotto.com/angular-2-forms-template-driven
https://www.youtube.com/watch?v=8CbZCmAwBCc
angular 2 testing guide
https://medium.com/google-developer-experts/angular-2-testing-guide-a485b6cb1ef0#.5m3eod3o5
visual studio code
https://code.visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf

angular 2 pizza code - todd motto 
https://github.com/toddmotto/angular-pizza-creator
angular 2 testing link
https://angular.io/resources/live-examples/testing/ts/app-specs.eplnkr.html
https://angular.io/docs/ts/latest/guide/testing.html#
asp.net core week - telerik
http://www.telerik.com/blogs/announcing-a-week-of-aspnet-core?utm_source=Twitter&utm_medium=social-owned&linkId=32344861
visual studio toolbox
https://channel9.msdn.com/Shows/Visual-Studio-Toolbox/Mads-Kristensen-Extensions
angular 2 authentication using behaviours
https://netbasal.com/angular-2-persist-your-login-status-with-behaviorsubject-45da9ec43243#.ltxtpef85
angular 2 - tesla implementation
https://toddmotto.com/building-tesla-range-calculator-angular-2-reactive-forms

organizing angular 2 modules
http://www.slideshare.net/ChristofferNoring/angular-modules-in-depth
.net core blog
https://blogs.msdn.microsoft.com/dotnet/2016/12/13/the-year-in-net-visual-studio-2017-rc-and-net-core-updated-on-net-with-stephen-cleary-and-luis-valencia-ulterius-inferno-bastion-logeek-night/?utm_source=dlvr.it&utm_medium=twitter

john papa angular 2
https://www.pluralsight.com/blog/software-development/john-papa-angular2

Svg and canvas in angular 2 - teropa
http://teropa.info/blog/2016/12/12/graphics-in-angular-2.html

Lazy Loading in ng2
https://softwarearchitekt.at/post/2016/12/09/lazy-loading-with-angular-material-from-talk-at-ng-be-belgium-december-20161.aspx

angular 2 testing
https://medium.com/google-developer-experts/angular-2-testing-guide-a485b6cb1ef0#.knv05uee8

using vsts with github for continuos integration
https://blogs.msdn.microsoft.com/mvpawardprogram/2016/11/29/visual-studio-team-services/
D3 and angular 2 charting
https://github.com/swimlane/ng2d3
https://www.youtube.com/watch?v=FlpxvsJsIpk&feature=youtu.be

choosing asp.net tech stack
Choosing the Right Tech Stack for Your ASP.NET App

Deploying .net applications on HEROKU
https://zimmergren.net/building-an-asp-net-5-web-application-net-core-and-host-it-in-the-heroku-cloud/

Free Tools
Free Conferencing
https://www.uberconference.com/
Free Document sharing
Google Drive
Free Source Code Repository
Git /Github

Free Continuous integration
VSTS /Circle CI

Free Cloud Deployment
Azure/Heroku

angular 2 animations
https://medium.com/google-developer-experts/angular-2-animate-router-transitions-6de179e00204#.a2z4s8x1e
OAuth0 authentication
https://toddmotto.com/angular-2-authentication 
by Todd Motto

OAhuth0 Issue resolution
If you get the error from the chrome browser console when making call to oauth0
No 'Access-Control-Allow-Origin' header is present on the requested resource
then make the following changes in the client settings of oauth set the 
Allowed Callback URLs   to the list of call back url's that are allowed
Ex. in Dev I had to add http://localhost:3000/


Angular 2 JWT authentication
http://jasonwatmore.com/post/2016/09/29/angular-2-user-registration-and-login-example-tutorial

Api routing in .net core - ardalis
http://ardalis.com/specifying-api-routes-in-aspnet-core
.net tooling in visual studio 2017
https://channel9.msdn.com/Events/Connect/2016/149
angular 2 or react
https://medium.com/@nmamikonyan/when-choose-react-or-angular-2-d4006cd6617c#.jn7tmaoxq
.net standard
https://weblog.west-wind.com/posts/2016/Nov/23/NET-Standard-20-Making-Sense-of-NET-Again
Real World ASPNET Core MVC Filters - ardalis
http://ardalis.com/real-world-aspnet-core-mvc-filters

angular 2 and charts
https://github.com/swimlane/ng2d3
angular 2 air
https://www.youtube.com/watch?v=cNre9NQ24y4
MIcrosoft life cycle management
Microsoft Application Lifecycle Management
Entity Framework 1.1
https://blogs.msdn.microsoft.com/mvpawardprogram/2016/11/22/entity-framework-core/


ASpnet lozalization
https://github.com/damienbod/AspNet5Localization

useful visual studio code extensions
http://www.hanselman.com/blog/VisualStudioCodeJustKeepsGettingBetterWithExtensions.aspx
angular 2 cli
https://www.youtube.com/watch?v=uBRK6cTr4Vk
Avoiding dependencies in c# - steve smith
http://ardalis.com/avoiding-dependencies
Choosong between .net core and .net framework
https://docs.microsoft.com/en-us/dotnet/articles/standard/choosing-core-framework-server

Samples of asp.net core
https://channel9.msdn.com/coding4fun/blog/45-and-counting-ASPNET-Core-Samples?WT.mc_id=dlvr_twitter_ch9
localization in angular 2
https://github.com/ocombe/ng2-translate

angular 2 snippets in visual studio
https://marketplace.visualstudio.com/items?itemName=MadsKristensen.Angular2SnippetPack
angular 2 with asp.net core = deborah
https://github.com/DeborahK/angular2-aspnetcore

asp.net angular 2 - Steve SAnderson
http://dotnetrocks.com/?show=1374
DEV intesection 2016 - Las vegas Videos
https://channel9.msdn.com/Events/DEVintersection/DEVintersection-Las-Vegas-2016?sort=status&direction=desc
Configure a proxy for your API calls with Angular CLI
http://juristr.com/blog/2016/11/configure-proxy-api-angular-cli/
Education.com
 - mickelled@cybage.com
 - Cybage@123

Angular authentication with JSon Web Tokens
http://angularjs.blogspot.in/2016/11/easy-angular-authentication-with-json.html

Angular 2 testing guide 
https://angular.io/docs/ts/latest/guide/testing.html

Sample Demos using angular material 2 components
https://github.com/angular/material2/tree/master/src/demo-app

Running Unit Tests for your .NET Core projects in Visual Studio Team Services (VSTS)
https://zimmergren.net/running-unit-tests-for-your-net-core-projects-in-visual-studio-team-services-vsts/

Angular 2 with CLI video http://juristr.com/blog/2016/10/lets-create-ur-first-ng2-app/

*Auto Import * extension for Visual Studio code for angular 2 intellisense

Helpful Visual Studio Code Extensions
http://code.visualstudio.com/blogs

EF Core tips - julie lerman
http://thedatafarm.com/data-access/ef-core-lets-us-finally-define-notracking-dbcontexts/

Changing sclaes in visio
http://ardalis.com/how-to-change-drawing-scale-in-visio-professional
angular 2 in 60 moins- dan wahlin

https://docs.google.com/presentation/d/1GRvZUVk9p5N9QCBUJxUpka9yGqNh6S7C7C3gWsYA_4w/edit#slide=id.g1827794c4a_0_25
debugging .net core
https://github.com/OmniSharp/omnisharp-vscode/blob/master/debugger.md
angular 2 cli
https://t.co/BpGnng4HM0

angular 2 - getting started  - Deborah kurata - SLide 75 for ng guard and how to handle long running async operations



Shane Boyer - Service Stack
http://docs.servicestack.net/releases/v4.5.2.html

BuiltWith Web Analytics
http://ardalis.com/builtwith-web-analytics
Complete list of DOm events
https://developer.mozilla.org/en-US/docs/web/events

hot module in angular 2
https://teropa.info/blog/2016/08/08/angular-2-hot-loading-with-ngrx-store-and-webpack.html
aspnet core in apache and nginx
http://tattoocoder.com/using-apache-web-server-as-reverse-proxy-for-aspnetcore/?utm_content=buffer74c4b&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

useful .net links
https://github.com/quozd/awesome-dotnet

ui based authorization in core
http://andrewlock.net/modifying-the-ui-based-on-user-authorisation-in-asp-net-core/?utm_content=buffer1044a&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

Angular 2 autocomplete with aspnet core
https://github.com/damienbod/Angular2AutoCompleteAspNetCoreElasticsearch


Exception hnadling in Core
https://weblog.west-wind.com/posts/2016/Oct/16/Error-Handling-and-ExceptionFilter-Dependency-Injection-for-ASPNET-Core-APIs

angular material 2
https://www.youtube.com/watch?list=PLqpqdyTTQTuGjMe156rBiu_I3HDR4K_BP&v=_ThyihCWWmU

windows service from .net core
https://github.com/dasMulli/dotnet-win32-service

How to reference an existing .NET Framework Project in an ASP.NET Core 1.0 Web App
http://www.hanselman.com/blog/HowToReferenceAnExistingNETFrameworkProjectInAnASPNETCore10WebApp.aspx

building intelligence using data in core
http://www.hanselman.com/blog/ExploringASPNETCoreWithDockerInBothLinuxAndWindowsContainers.aspx?utm_content=buffer084d2&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

asp.net core and docker
http://www.hanselman.com/blog/ExploringASPNETCoreWithDockerInBothLinuxAndWindowsContainers.aspx?utm_content=buffer084d2&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

html css plugin for Code
This may be my favorite plugin for @code. It's called HTML CSS Support, & autofills available classes based on linked CSS. 

Material Icons
https://design.google.com/icons/

Custom Authorization
http://andrewlock.net/custom-authorisation-policies-and-requirements-in-asp-net-core/?utm_content=buffer14b0c&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

AntiForgery 
https://github.com/aspnet/Antiforgery/blob/dev/samples/AntiforgerySample/Startup.cs

angulat cli- generate componenets
https://egghead.io/lessons/angular-2-how-do-i-generate-components-with-the-angular-cli?utm_content=buffer79293&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

asp.net core in enterprise
http://odetocode.com/blogs/scott/archive/2016/10/11/asp-net-core-and-the-enterprise-part-1ndashframeworks.aspx

popular dev sites 
http://www.lyalin.com/2016/10/10/top-ten-most-popular-developer-links-for-the-week-of-10316/

INternet Speed Test
https://fast.com/
http://www.speedtest.net/?a=1


Software craftmanship with Steve Smith
https://soundcloud.com/esc-podcast/talking-software-craftmanship-with-steve-smith
angular 2 material
https://www.youtube.com/watch?v=E4g1hdk9oW0
POST-REDIRECT-GET using TempData in ASP.NET Core
http://andrewlock.net/post-redirect-get-using-tempdata-in-asp-net-core/?utm_source=twitterfeed&utm_medium=facebook
Using GIT repositories
https://www.visualstudio.com/en-us/articles/news/2016/sep-21-team-services#import-repository

this week in ,net
https://blogs.msdn.microsoft.com/dotnet/2016/10/04/the-week-in-net-on-net-on-cecil-naudio-speechcentral-hand-of-fate/
centralised logging in .net
http://blog.getseq.net/centralized-asp-net-core-logging-in-one-line-of-code/
open Id
http://andrewlock.net/an-introduction-to-openid-connect-in-asp-net-core/?utm_source=twitterfeed&utm_medium=facebook
View Component
https://blogs.msdn.microsoft.com/laurieatkinson/2016/10/01/build-a-reusable-view-component-in-asp-net-core/

asp.net core and ng2 
https://github.com/FabianGosebrink/ASPNET-Core-Angular2-Webpack-StarterTemplate
UPdated DAL - Miguel Castro
https://github.com/miguelcastro67/DAL

https://blogs.msdn.microsoft.com/winsdk/2016/09/29/visual-studio-team-services-and-microsoft-accounts-vsts-and-msas/
How to Experiment With Core Debugging in VS Code
https://revdebug.com/how-to-experiment-with-code-debugging-in-vs-code.html?utm_content=bufferdef97&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

https://channel9.msdn.com/Blogs/Seth-Juarez/What-is-NET-Standard

Setup Angular2 & TypeScript in a ASP.​NET Core project using Visual Studio
http://asp.net-hacker.rocks/2016/08/08/setup-angular2-typescript-aspnetcore-in-visualstudio.html

some hints on changes from ng1->2 and how to approach it
https://angular.io/docs/ts/latest/guide/upgrade.html#!#bootstrapping-a-hybrid-1-2-phonecat

DTO's
http://us13.campaign-archive1.com/?u=ddf5f72371bc4c837a6667f27&id=3d17adc309 


spa fallback route in asp.net core
https://github.com/aspnet/JavaScriptServices/tree/dev/src/Microsoft.AspNetCore.SpaServices#routing-helper-mapspafallbackroute


angular 2 and asp.net core - SPA
http://blog.stevensanderson.com/2016/10/04/angular2-template-for-visual-studio/
authorization in asp.net core
http://andrewlock.net/introduction-to-authorisation-in-asp-net-core/

angular 2 links
http://blog.thoughtram.io/angular/2016/09/15/angular-2-final-is-out.html


Sharing authorization asnet and asnet core
https://t.co/2Fuvv85Xbn
ms ignite
https://www.youtube.com/channel/UCrhJmfAGQ5K81XQ8_od1iTg

refactoring aspnet core
http://ardalis.com/refactoring-static-config-access

building docker for aspnet core
https://blogs.msdn.microsoft.com/stevelasker/2016/09/29/building-optimized-docker-images-with-asp-net-core/
angular router and lazy loading
https://www.youtube.com/watch?v=QLns6s02O48

identity server and aspnet core
https://damienbod.com/2016/10/01/identityserver4-webapi-and-angular2-in-a-single-asp-net-core-project/

Docker for windows https://blogs.msdn.microsoft.com/monub/2016/09/20/145/ Welcome to the saturn wiki!

angular 2 linting
https://github.com/mgechev/codelyzer

angular 2 and aspnet core
https://devblog.dymel.pl/2016/09/08/aspnet-core-with-angular2-tutorial/

Debugging azure apps
https://t.co/jkakJ0h9El

Rick Starul ng2 and aspnet core
https://weblog.west-wind.com/posts/2016/Sep/28/External-Network-Access-to-Kestrel-and-IIS-Express-in-ASPNET-Core
https://github.com/RickStrahl/AlbumViewerVNext

Javascript services
http://blog.nbellocam.me/2016/08/24/javascriptservices-asp-net-core/?utm_source=twitterfeed&utm_medium=facebook
aspnet core + angular 2 template
https://visualstudiogallery.msdn.microsoft.com/31a3eab5-e62b-4030-9226-b5e4c9e1ffb5

setting anglar 2 in asp.net core
http://www.chanderdhall.com/posts/setup-angular2-0-with-typescript-in-aspnet-core1-0-using-visual-studio-code

John Papa - Angular 2 sample app
https://github.com/johnpapa/event-view

identity server 4
https://www.scottbrady91.com/Identity-Server/Getting-Started-with-IdentityServer-4

angular 2 material - Kara
https://www.youtube.com/watch?v=0q9FOeEELPY

this week 
https://blogs.msdn.microsoft.com/dotnet/2016/09/27/the-week-in-net-on-net-on-orchard-2-mocking-on-core-storyteller-armello/
Sample docker in aspnet core
https://wannabeegeek.com/2016/09/26/running-your-first-dotnet-core-app-in-a-docker-container/

LOcalization in core
http://andrewlock.net/localising-the-displayattribute-and-avoiding-magic-strings-in-asp-net-core/?utm_content=bufferdb67d&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

Adding caching to webapi
https://github.com/filipw/Strathweb.CacheOutput?utm_content=buffer59f0f&utm_medium=social&utm_source=facebook.com&utm_campaign=buffer

angular 2 start tutorial - tour of heroes
https://angular.io/docs/ts/latest/tutorial/

angular 2 material
https://github.com/kara/leashed-in
https://github.com/jelbourn/material2-app

How To Specify Framework When Running ASPNET Core Apps
http://ardalis.com/how-to-specify-framework-when-running-aspnet-core-apps

SETTING THE NLOG DATABASE CONNECTION STRING IN THE ASP.NET CORE APPSETTINGS.JSON
https://damienbod.com/2016/09/22/setting-the-nlog-database-connection-string-in-the-asp-net-core-appsettings-json/


Secure Your ASP.NET Core Application From Image Hotlinking
http://en.xn--mgbz4cf.com/post/secure-your-aspnet-core-application-from-image-hotlinking?utm_source=twitterfeed&utm_medium=twitter


Debug Dockerized .NET Core Apps with VS Code
http://www.bloggedbychris.com/2016/08/03/debug-dockerized-net-core-apps-code/

Deploy an ASP.NET container to a remote Docker host
https://azure.microsoft.com/en-gb/documentation/articles/vs-azure-tools-docker-hosting-web-apps-in-docker/

MIgration asp.net to asp.net core
https://docs.asp.net/en/latest/migration/index.html

localization in asp.net core

http://andrewlock.net/adding-localisation-to-an-asp-net-core-application/

Databse migrations and seeds
http://odetocode.com/blogs/scott/archive/2016/09/20/database-migrations-and-seeding-in-asp-net-core.aspx

Keeping clean startup
http://odetocode.com/blogs/scott/archive/2016/08/30/keeping-a-clean-startup-cs-in-asp-net-core.aspx?utm_source=twitterfeed&utm_medium=facebook

Reusing Configuration in asp.net core
https://blogs.msdn.microsoft.com/dotnet/2016/09/21/reusing-configuration-files-in-asp-net-core/?utm_source=dlvr.it&utm_medium=twitter

Building Docker Images for .NET Core Applications
https://docs.microsoft.com/en-us/dotnet/articles/core/docker/building-net-docker-images
VSTS continuous integration and deployment
https://t.co/9mrdUpIQ4u


montessori education
http://montessoriradmoor.org/what-is-montessori/

asp.net core , angular 2 and angular cli
http://asp.net-hacker.rocks/2016/09/19/aspnetcore-and-angular2-using-dotnetcli-and-vscode.html

localization in asp.net core
https://t.co/5vhgUQIjxn

docker and asp.net core
https://docs.microsoft.com/en-us/dotnet/articles/core/docker/visual-studio-tools-for-docker

gulp in asp.net core

http://www.elanderson.net/2016/09/change-from-bundle-minifier-to-gulp-in-visual-studio/

Identity Server 4 in asp.net core
https://blogs.msdn.microsoft.com/webdev/2016/09/19/introducing-identityserver4-for-authentication-and-access-control-in-asp-net-core/


DEvice testing 
Tactics and Tools for Troubleshooting Front-end Web Development - Pluralsight

self contained .net core
http://www.hanselman.com/blog/SelfcontainedNETCoreApplications.aspx

introducing ng2 module features
https://johnpapa.net/introducing-angular-modules-feature-modules-2/?utm_source=twitter.com&utm_medium=social&utm_campaign=buffer&utm_content=buffer477e9


.net core with docker
https://docs.microsoft.com/en-us/dotnet/articles/core/docker/building-net-docker-images


google clasroom reference

https://www.youtube.com/watch?v=tr_xjmlJZUM&list=PLyxgC4h9t-x-STj7W9PzfOVdsHt013IYK


nice ng2 aspnet github
https://github.com/chsakell

angular 2 samples website
http://www.syntaxsuccess.com/angular-2-articles


editing markdown

http://blog.devmatter.com/editing-markdown-in-visual-studio-2015/

asp.net core routing
https://docs.asp.net/en/latest/mvc/controllers/routing.html

nicce web
http://ardalis.com/configuring-aspnet-core-apps-with-webhostbuilder
angular 2 routing
https://vsavkin.com/the-powerful-url-matching-engine-of-angular-router-775dad593b03#.8kq413wuo

tips for company
http://happymanifesto.com/2016/09/06/next-jump-11-tips-creating-great-workplace/

Github new features
https://github.com/universe-2016

Adding BI into your app

https://channel9.msdn.com/Shows/Visual-Studio-Toolbox/Integrating-Power-BI-Into-Your-Web-Applications?WT.mc_id=dlvr_twitter_ch9

bootstrap modal dialogs
https://weblog.west-wind.com/posts/2016/Sep/14/Bootstrap-Modal-Dialog-showing-under-Modal-Background

javascript dependencies in angular 2
https://weblog.west-wind.com/posts/2016/Sep/12/External-JavaScript-dependencies-in-Typescript-and-Angular-2#jQueryandPlugins

Adding externla Javascript dependencies in angular 2 typescript
https://weblog.west-wind.com/posts/2016/Sep/12/External-JavaScript-dependencies-in-Typescript-and-Angular-2

asp,net core angular and identity server
https://damienbod.com/2015/11/08/oauth2-implicit-flow-with-angular-and-asp-net-5-identity-server/

asp.net core security http://www.binaryintellect.net/articles/b957238b-e2dd-4401-bfd7-f0b8d984786d.aspx?utm_source=twitterfeed&utm_medium=facebook

Good blog for asp.net core and angular 
https://damienbod.com/

font-awesome icons
http://fontawesome.io/icons/

good web
http://www.asp.net/

visio scale change
http://ardalis.com/how-to-change-drawing-scale-in-visio-professional
angular 2 charts
http://valor-software.com/ng2-charts/

specifying api attributes in webapi
http://ardalis.com/specifying-api-routes-in-aspnet-core

Checking your grammar 
Add https://www.grammarly.com/ add in for chrome

Testing Tools
Add Postman as Chrome Add in for testing Rest Services - Reference Wildermuth

efcore missing features
http://weblogs.asp.net/ricardoperes/missing-features-in-entity-framework-core-1

asp.net core model binding
https://channel9.msdn.com/Series/aspnetmonsters/ASPNET-Monsters-63-Model-Binding-in-ASPNET-Core?WT.mc_id=dlvr_twitter_ch9

git for windows
https://blogs.msdn.microsoft.com/visualstudioalm/2016/09/03/whats-new-in-git-for-windows-2-10/

entrepreneur video
http://www.forbes.com/sites/infiniti/2016/09/01/inside-a-venture-capitalists-mind-what-it-takes-to-be-a-successful-entrepreneur/#4407a88d3183

visual studio useful tips
http://www.hanselman.com/blog/VisualStudiosMostUsefulAndUnderusedTips.aspx

asp.net core and angular 2
https://damienbod.com/2016/06/12/asp-net-core-angular2-with-webpack-and-visual-studio/
asp.net core great videos
https://vimeo.com/180155167?ref=tw-share

asp.net core and organizing folders in features
https://msdn.microsoft.com/magazine/mt763233

asp.net core github samples
https://github.com/aspnet
nginx and aspnert core
http://rehansaeed.com/nginx-asp-net-core-depth/
iot
https://t.co/OHRxu6aUzc
windowsondevices.com


Using JSON in SQL Server 2016 and Azure SQL Database
https://channel9.msdn.com/Shows/Data-Exposed/Using-JSON-in-SQL-Server-2016-and-Azure-SQL-Database?WT.mc_id=dlvr_twitter_ch9

opening command prompt from Visual Studio using extension
https://visualstudiogallery.msdn.microsoft.com/4e84e2cf-2d6b-472a-b1e2-b84932511379

protractor scripsts in visual studio
https://blogs.msdn.microsoft.com/wushuai/2016/08/24/debug-protractor-script-in-visual-studio-code/

npm install issue workaround
https://github.com/npm/npm/issues/6841

injecting dependencies in asp.net core using json file
https://radu-matei.github.io/blog/aspnet-core-json-dependency-injection/

undo redo efcore in asp.net core
https://damienbod.com/2016/08/29/implementing-undo-redo-in-asp-net-core/

asp.net core and session management
http://andrewlock.net/an-introduction-to-session-storage-in-asp-net-core/?utm_content=buffer3ae5e&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

asp.net core package search
http://packagesearch-staging.azurewebsites.net/

preventing image hotlinking
http://en.xn--mgbz4cf.com/post/secure-your-aspnet-core-application-from-image-hotlinking

efcore modelling
https://docs.efproject.net/en/latest/modeling/keys.html

efcore with julie lerman
https://github.com/julielerman/EFCore-ASPNetCore-WebAPI-RTM

modelling many to many relationship

https://docs.efproject.net/en/latest/modeling/relationships.html#many-to-many


angular 2 code snippets - john papa

https://marketplace.visualstudio.com/items?itemName=johnpapa.Angular2

angular 2 tips
http://developer.telerik.com/featured/19-tips-to-make-learning-angular-2-easier/

Git videos
https://blogs.msdn.microsoft.com/wriju/2016/07/12/git-extension-videos/

async in .net
https://channel9.msdn.com/Events/aspConf/aspConf/Async-in-ASP-NET

http://hanselminutes.com/327/everything-net-programmers-know-about-asynchronous-programming-is-wrong

aspnet weekly meetings
https://live.asp.net/
https://blogs.msdn.microsoft.com/dotnet/2016/07/19/the-week-in-net-7192016/
https://blogs.msdn.microsoft.com/dotnet/2016/08/23/the-week-in-net-8232016/
https://blogs.msdn.microsoft.com/dotnet/2016/08/23/the-week-in-net-8232016/

GItHub and VSTS integration
https://nkdagility.com/open-source-vsts-tfs-github-better-devops/?utm_source=ganshani.com&utm_medium=1gigtech

Async nice sample

http://www.asp.net/mvc/overview/performance/using-asynchronous-methods-in-aspnet-mvc-4


 setting env variable in asp.net core
http://andrewlock.net/how-to-set-the-hosting-environment-in-asp-net-core/


asp.net core and docker
https://katacoda.com/courses/dotnet-in-docker

asp.net core deep dive
https://channel9.msdn.com/Events/Visual-Studio/Visual-Studio-Live-Redmond-2016/TH17?WT.mc_id=dlvr_twitter_ch9

asp.net core docs
https://docs.asp.net
samples
https://github.com/aspnet

asp.net core - what you need to know

https://raygun.com/blog/2016/08/net-core-1-0-release-get-started/?utm_content=buffer9b64a&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

sql server migrations
http://www.red-gate.com/library/readyroll-visual-studio-migrations-demo?utm_source=twitter&utm_medium=social&utm_campaign=ReadyRoll&utm_content=VS0616

Cache repository

http://ardalis.com/building-a-cachedrepository-via-strategy-pattern

http://ardalis.com/introducing-the-cachedrepository-pattern

msdn aspnet community link

https://blogs.msdn.microsoft.com/webdev/

http://docs.asp.net/en/latest/migration/identity.html?utm_source=twitterfeed&utm_medium=facebook
Uploading and returning files in ASP.NET MVC
http://www.prideparrot.com/blog/archive/2012/8/uploading_and_returning_files?utm_content=buffer4b271&utm_medium=social&utm_source=facebook.com&utm_campaign=buffer

aspnet core and angular

https://www.youtube.com/watch?v=HAjUJOc7yW4&feature=youtu.be&a

http://www.fiyazhasan.me/configuring-typescript-for-asp-net-core-apps/

net core libraries collections
https://github.com/thangchung/awesome-dotnet-core

kestrel
https://vimeo.com/172009499?utm_content=buffer8293c&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer
Silos of SPA

http://www.codemag.com/article/1605081 

angular 2 cli
https://www.youtube.com/watch?v=obbdFFbjLIU&feature=youtu.be

Configure Url's for kestrel

http://andrewlock.net/configuring-urls-with-kestrel-iis-and-iis-express-with-asp-net-core/?utm_content=buffer72abd&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

Security in aspnet core
https://github.com/IdentityServer/IdentityServer4.Samples

github.com/leastprivilege/aspnetcoresecuritysamples

https://github.com/blowdart/AspNetAuthorizationWorkshop

https://docs.asp.net/en/latest/security/authorization/index.html
https://blog.mariusschulz.com/2016/07/19/securing-authentication-cookies-in-asp-net-core

openid and oauth2 in asp.net core
http://andrewlock.net/an-introduction-to-openid-connect-in-asp-net-core/?utm_content=buffer97768&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

authnticating with linkedin
https://auth0.com/blog/authenticating-a-user-with-linkedin-in-aspnet-core/

authnevtication with facebook
http://andrewlock.net/an-introduction-to-oauth-2-using-facebook-in-asp-net-core/?utm_content=bufferafb67&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer


http://andrewlock.net/a-look-behind-the-jwt-bearer-authentication-middleware-in-asp-net-core/?utm_content=buffere4f0a&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer
http://www.jerriepelser.com/blog/adding-parameters-to-openid-connect-authorization-url

VS 2015 - 15 productivity improvements
https://channel9.msdn.com/Shows/Visual-Studio-Toolbox/Developer-Productivity-in-VS-2015-and-VS-15

aspnet spa

https://github.com/txchen/dotnet-spa

https://vimeo.com/113704451

asp.net core on azure without subscription

https://tryappservice.azure.com/


.Net conf

https://blogs.msdn.microsoft.com/dotnet/2016/06/09/thank-you-for-watching-dotnetconf-2016/

asp.net core general

Removing Asp.net Core RC1 steps
http://www.binaryintellect.net/articles/8d233bb2-e46f-49a7-9e25-9ea3804c9952.aspx


https://weblog.west-wind.com/posts/2016/Jun/29/First-Steps-Exploring-NET-Core-and-ASPNET-Core

Asp.net core -Yo Man templates for different application types

http://blog.stevensanderson.com/

http://www.asp.net/
identity and access mgmt

http://www.addskills.se/kunskapsbanken/tidigare-webinars/devsum16-dominick-baier-whats-new-in-asp.net-core-1.0-security

Some samples of identity
https://github.com/aspnet-contrib/AspNet.Security.OAuth.Providers/tree/dev/src

https://www.youtube.com/channel/UCV4_I8ZPuMlClu7GQXz0z6g

http://donovanbrown.com/

https://www.youtube.com/watch?v=3AdRWtdQu0U

https://weblog.west-wind.com/posts/2016/Jun/13/ASPNET-Core-and-NET-Core-Overview

http://developer.telerik.com/featured/net-cli-decoded/

https://blogs.msdn.microsoft.com/webdev/2016/06/08/notes-from-the-asp-net-community-standup-june-2-2016/

http://tattoocoder.com/weekly-ink-06-06-2016/?utm_content=buffer7fc2c&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

Clean code with DI in asp.net core

http://ardalis.com/writing-clean-code-in-aspnet-core-with-di
https://msdn.microsoft.com/en-us/magazine/mt703433

asp.net core and docker
https://channel9.msdn.com/Events/dotnetConf/2016/Deploying-ASPNET-Core-applications-using-Docker-Containers

**Upgrading from different version of asp.net core**

http://weblog.west-wind.com/posts/2015/Aug/11/Upgrading-ASPNET-5-Projects-between-Beta-Versions

asp.net core and webapi security

https://channel9.msdn.com/Events/dotnetConf/2016/Building-Secure-Web-APIs-with-ASPNET-Core

aspnet core and dependency injection
http://pakrym.com/aspnetcore-dependency-container/

**Asp.net core with Angular 2**

https://github.com/aspnet/javascriptservices
https://github.com/aspnet/JavaScriptServices/tree/dev/src/Microsoft.AspNetCore.SpaServices

https://www.youtube.com/watch?v=ufBbGMLgSj0

http://www.mithunvp.com/angular-2-in-asp-net-5-typescript-visual-studio-2015/

http://www.towfeek.se/2016/05/getting-started-with-angular2-rc1-and-aspnet-core-1-0-rc2-using-visualstudio-2015-and-gulp/
Specifying the asp.net version

http://ardalis.com/how-to-specify-framework-when-running-aspnet-core-apps

http://tattoocoder.azurewebsites.net/angular2-aspnet5-spa-template/
The code on github is at https://github.com/aspnet/NodeServices/tree/master/samples/angular/MusicStore
http://blog.stevensanderson.com/2016/05/02/angular2-react-knockout-apps-on-aspnet-core/
https://www.youtube.com/watch?v=ZkYExd8ligQ&feature=youtu.be&a

yeoman generator for asp.net core

https://docs.asp.net/en/latest/client-side/yeoman.html#create-an-asp-net-app

**ASp.net and Docker**

https://lostechies.com/gabrielschenker/2016/05/17/running-and-debugging-an-asp-net-core-rc2-application-running-in-docker/

**ASp.Net Identity - Reset password**

http://stackoverflow.com/questions/22516818/how-to-reset-password-with-usermanager-of-asp-net-mvc-5

**Task Runners using Gulp**

http://docs.asp.net/en/latest/client-side/using-gulp.html

https://github.com/spboyer/cleanshave

asp.net core and WCF

http://tattoocoder.com/asp-net-core-getting-clean-with-soap/

asp.net core starter kit

https://github.com/kriasoft/aspnet-starter-kit


**Angular 2**

https://vsavkin.com

angular and cli

http://developer.telerik.com/featured/rapid-cross-platform-development-angular-2-cli/
Excel and angukalar

https://blogs.msdn.microsoft.com/richard_dizeregas_blog/2016/06/07/using-onedrive-and-excel-apis-in-the-microsoft-graph-for-app-storage/

Angular Style Guide
https://angular.io/docs/ts/latest/guide/style-guide.html

Angular2 - RC1 setup

http://www.towfeek.se/2016/05/upgrading-to-angular-2-rc1-from-beta-lessons-learned/

System COnfig Js details

https://angular.io/docs/ts/latest/quickstart.html#!#systemjs

Angular parent child communication

http://mean.expert/2016/05/21/angular-2-component-communication/

Angular immutable 

http://victorsavkin.com/post/133936129316/angular-immutability-and-encapsulation

angular 2 and music player

https://github.com/NathanWalker/ngTunes

angular 2 and tree view

http://www.syntaxsuccess.com/viewarticle/lazy-loaded-treeview-in-angular-2.0
https://github.com/thelgevold/angular-2-samples/tree/master/components/lazy-loaded-tree-view

Amgular marterial 2 

https://github.com/kara/puppy-love-io

Angular  Documentation

http://angulardoc.cfapps.io/?platform=hootsuite

Angular 2 - FOrce awakens - John Papa

https://www.youtube.com/watch?v=1lBxgACVcrQ&feature=youtu.be&a

Angular 2 samples dfrom egghead

https://github.com/eggheadio/angular2-examples/blob/master/README.md

Angular 2 universal

https://www.youtube.com/watch?v=MtoHFDfi8FM

angular and uifabric

https://blog.mastykarz.nl/build-angular-applications-with-style-table-component-ngofficeuifabric/

Angular 2 routing

https://github.com/jlsuarezs/RoutingExample

Debugging

Install Augury plugin from chrome  

https://www.youtube.com/watch?v=u5uixFNEF3I&list=PLOa5YIicjJ-WDC7tEgD_krKalYWVnixXE&index=19&utm_content=buffer89a01&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

Angular conference video
https://www.youtube.com/channel/UCm9iiIfgmVODUJxINecHQkA

https://github.com/johnpapa/angular2-force

Bootstrap multiple components

 https://github.com/angular/angular.io/blob/master/public/docs/_examples/server-communication/ts/app/main.ts

 https://angular.io/docs/ts/latest/api/platform/browser/bootstrap-function.html

https://www.mediacurrent.com/blog/building-wundergroundcom-drupal-angular-2-challenge-1-how-bootstrap

https://blog.sstorie.com/bootstrapping-multiple-angular-2-applications-on-the-same-page/

Angular 2 - RC changes 
https://github.com/DeborahK/Angular2-GettingStarted/tree/master/APM%20-%20Final%20Updated

Angular 2 - reducing size in production 

http://blog.mgechev.com/2016/06/26/tree-shaking-angular2-production-build-rollup-javascript/

Problem Solver for ng-2
http://blogs.msmvps.com/deborahk/angular-2-getting-started-problem-solver/

**Upgrading Asp.Net Core RC1 to RC2**

http://ardalis.com/upgrading-from-aspnet-core-rc1-to-rc2-guide

Entity Frmeawork RC2

https://blogs.msdn.microsoft.com/dotnet/2016/05/16/announcing-entity-framework-core-rc2/

EF Core
https://channel9.msdn.com/Series/aspnetmonsters/ASPNET-Monsters-Episode-48-Configuring-Entity-Framework


**ng1 and ng 2 comparison**

https://angular.io/docs/ts/latest/cookbook/a1-a2-quick-reference.html

**asp.net core - RC2 **

https://github.com/aspnet/Identity

https://github.com/aspnet/home

https://www.microsoft.com/net/core#windows

**migrating from asp.net core rc1 -> rc2**

https://blogs.msdn.microsoft.com/webdev/2016/05/16/announcing-asp-net-core-rc2/

**Visual Studio 2015 and ng-2**

http://tattoocoder.com/how-to-vs2015-angular2/?utm_content=buffer53025&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

**Entity Framework core and asp.net core**

https://github.com/julielerman/EFCore-ASPNETCore-WebAPI-PostgreSQL-in-CoreCLR-RC2

https://carlos.mendible.com/2016/07/11/step-by-step-dotnet-core-and-entity-framework-core/?utm_source=dlvr.it&utm_medium=twitter

**ng2 server side rendering with tree view**

http://www.syntaxsuccess.com/viewarticle/server-side-rendering-in-angular-2.0


Documentation

Readme.io



Csv Reader and Writer

http://tutorials.pluralsight.com/microsoft-net/building-a-generic-csv-writer-reader-using-reflection 

Software Tools

http://tattoocoder.com/whats-in-your-bag/?utm_content=buffer505cf&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

CQRS and histrical crud
https://msdn.microsoft.com/en-us/magazine/mt149362?author=dino+esposito

code at https://t.co/kdpjGdANzW


Azure

https://mva.microsoft.com/en-US/training-courses/microsoft-azure-fundamentals-8391?l=BfBcAzIz_504984382


Entity Framework - Performance Tips

https://www.simple-talk.com/dotnet/.net-tools/entity-framework-performance-and-what-you-can-do-about-it/


Free Agile Tools

Customizing Your Team Workflow with the Best of Kanban and Scrum
by Milena Pajic
We'll use this free tool agilefant (soloplan) for SCRUM
https://www.agilefant.com
applealpha007@gmail.com
DD
The other agilefant account is antcorpinc@gmail.com  DD
https://blogs.msdn.microsoft.com/webdev/2016/08/10/notes-from-the-asp-net-community-standup-august-9-2016/