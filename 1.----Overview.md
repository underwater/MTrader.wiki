# Application
This project is provides a sample stock trading application that allows the user to 

- view live streaming stock prices for a list of stocks
- initial a buy or sell order by clicking the respective ticker symbol 
- the order will pass through a fictive market module to confirm them
- the user can view at any time their positions and profit / loss 


# Technology
The project will follow a "clean" architecture approach with distributed system patterns including  CQRS, ES.  It will follow the micro-services structure and a single page application front end.  the Domain itself would greatly benefit from DDD patterns although in our simple project we won't go too deep .

A (starter) list of the technologies to be used in the project
•	Asp.Net  Core, Signal R
•	Docker, Azure DevOps, CI / CD
•	DDD, CQRS, ES, Event Store (ES)
•	TDD, BDD, xUnit, Fluent Assertions, MOQ

•	Polly (for retry logic / resiliency)
•	Swagger (to generate API Documentation)
•	Serilog (Logging)
•	AutoMapper (mapping DTOS to / from events, entities, commands, etc.)
•	RabbitMQ or Mediatr for (Message Bus / broker)

•	API Gateway
•	Redis (Caching)
•	MongoDb
•	Entity Framework / SQL

# Similar Projects
The project is inspired by the following open source projects
- https://github.com/AdaptiveConsulting/ReactiveTraderCloud
- https://github.com/EdwinVW/pitstop
- https://github.com/devmentors/DNC-DShop
