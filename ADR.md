#Architecture Decision Record

1. Single mqtt project - string is not versioned to one with trim and not - (fix this argument??). No need for nuget for now - not used in any other solution. 

1. After update do 3.0 multiple changes in code were mandatory to match new mqtt nuget. No new features came out of this work. (screenshot in attachments, add it here or to wiki folder in repo).

1. why in airport and plane mqtt client has a singleton lifetime?

1. host one instance only for testing - dockerise to 20x instances network how?

1. model or config - or model and config? what to put in common lib proj and how to name it, split it?

1. split client publisher with client subscriber - business req - no plane should be able to publish messages to apirport's mqtt topic

1. separate appsettings in each service implementing IHostedService or BackgroundService, not provided in model lib project as it should be environment agnostic
 https://stackoverflow.com/questions/27880433/using-iconfiguration-in-c-sharp-class-library/39548459#39548459

1. added strong typed configuration - launchsettings.json. Remember to set copy if newer in json file properties
https://docs.microsoft.com/pl-pl/archive/blogs/fkaduk/using-strongly-typed-configuration-in-net-core-console-app

1. airtraffic api - scoped as a singleton service ?

1. background service - provides execute async besides start and stop - thats what we need. Different service setup in program.cs
 https://docs.microsoft.com/pl-pl/dotnet/architecture/microservices/multi-container-microservice-net-applications/background-tasks-with-ihostedservice

1. why not mqtt for updating total service - http seems ok for per second post call per individual plane, mqtt d require another layer with service for handling traffic, decomposing individual messages from topic and figuring out what to do or update where, while web api could just get in endpoint params what is needed, which is in alignment with services each calling with its own plane so having this info already, no need to compose it into mqtt message and then retreiving, mqtt fits with one publisher, multiple subscribers not the other way around

1. http Api Client can go to nuget as a separate project/solution, as it is used by multiple of my solutions. However it d be only a few lines of code, so some code duplication is acceptable for now. Can be done later, when need occurs to provide extension methods for stuffing POST request Body etc... 

1. event definition is subscriber interface is necessary - plane service has DI and knows interface only, needs that reference to bind logic to event.

1. logging info vs debug where and what - todo
