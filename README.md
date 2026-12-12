> [!IMPORTANT]
> This repository has been archived and is no longer maintained. `Shuttle.Esb` has been deprecated and superseded by [Shuttle.Hopper](https://github.com/Shuttle/Shuttle.Hopper); see the [upgrade guide](https://pendel.co.za/upgrade-v21) for details.

# Service Bus Logging

```
PM> Install-Package Shuttle.Esb.Logging
```

## Configuration

```c#
services.AddServiceBusLogging(); // all logging options enabled
```

Specific logging options may be specified:

```c#
services.AddServiceBusLogging(builder =>
{
	builder.Options.PipelineTypes = new List<string> { "pieline-type-name" };
	builder.Options.PipelineEventTypes = new List<string> { "pieline-event-type-name" };
	builder.Options.AddPipelineType<PipelineType>();
	builder.Options.AddPipelineType(pipelineType);
	builder.Options.AddPipelineEventType<PipelineEventType>();
	builder.Options.AddPipelineEventType(pipelineEventType);
});
```