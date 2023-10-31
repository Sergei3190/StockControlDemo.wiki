1. ApiGateways - directory for gateways (bff) of desktop, mobile and web applications, respectively. The current example implements a web application gateway.

   - Web.Bff.StockControl - directory for the web application gateway.
  
     1. tests - tests.
     2. Web.StockControl.HttpAggregator - a microservice that aggregates all web requests for subsequent redirection using Yarp.ReverseProxy and gRPC to business logic microservice endpoints, which in turn are protected by the IdentityServer4 system.

2. BuildingBlocks - directory for connecting “blocks” of the application.

   - EventBus - directory for integration event buses.
    
     1. tests - tests.
     2. EventBus - the basic library of the integration event bus, on the basis of which you can implement the bus you need, for example Azure Bus or RabbitMQ, etc. In the current example, the RabbitMQ bus is implemented.
     3. EventBusRabbitMQ - RabbitMQ bus library with dead-letter exchanger.
     4. IntegrationEventLogEF - integration event log library. Thanks to this library, which in turn provides two database tables that are created in each microservice and store information about outgoing and incoming integration events, atomicity of outgoing integration events and data consistency between microservices is achieved.

3. Services - directory for microservices, business logic and libraries used in these microservices and web api microservices UI.

   - Common - contains common libraries for business logic microservices and web api UI microservices.
    
     1. Email.Service - a library for sending emails.
     2. FileParser.Service - file parsing library.
     3. Service.Common - a library that aggregates other common libraries + contains handlers and models common to microservices, including an integration event bus.

   - FileStorage - directory of the "file storage" microservice.
    
     1. tests - tests.
     2. FileStorage.API - web api, which is intended only for adding and deleting files. Storing data in MongoDB and Redis

   - Identity - directory of the “authentication and authorization system” microservice.
    
     1. tests - tests.
     2. Identity.API - web api
     3. Identity.API.BackgroundTasks - microservice of background tasks of the authentication and authorization system. Responsible for publishing and processing undelivered integration events of the authentication and authorization system.
     4. Identity.API.DAL - library for the access layer to data stored in the sql database.
     5. Identity.API.Domain - library of domain models.
     6. Identity.API.Models - library of “servicing” models.

   - Note - directory of the "Notes" microservice.
    
     1. tests - tests.
     2. Note.API - web api
     3. Note.API.DAL - library for the access layer to data stored in the sql database.
     4. Note.API.Domain - library of domain models.
     5. Note.API.Models - a library of “servicing” models.

   - Notification - directory of the "Notifications" microservice.
    
     1. tests - tests.
     2. Notification.API - web api, includes Hub signalR
     3. Notification.API.DAL - library for the access layer to data stored in the sql database.
     4. Notification.API.Domain - library of domain models.
     5. Notification.API.Models - a library of “servicing” models.

   - PersonalCabinet - directory of the "Personal Account" microservice.
    
     1. tests - tests.
     2. PersonalCabinet.API - web api
     3. PersonalCabinet.API.DAL - library for the access layer to data stored in the sql database.
     4. PersonalCabinet.API.Domain - library of domain models.
     5. PersonalCabinet.API.Models - a library of “servicing” models.

   - StockControl - directory of the "Warehouse accounting" microservice.
    
     1. tests - tests.
     2. StockControl.API - web api
     3. StockControl.API.DAL - library for the access layer to data stored in the sql database.
     4. StockControl.API.Domain - library of domain models.
     5. StockControl.API.Models - library of “servicing” models.
     6. StockControl.API.BackgroundTasks - microservice for background warehouse accounting tasks. Responsible for publishing and processing undelivered inventory system integration events.

4. UI - directory for UI microservices

   - StockControlSPA - SPA UI microservice
     1. Proxy - nginx settings.
     2. tests - tests.
     3. WebStockControl.API - backend microservice, used to provide endpoints for the front microservice
     4. wep-stock-control-spa - front-end microservice

#RU
1. ApiGateways - директория для шлюзов (bff) настольных, мобильных и веб приложений соответственно. В текущем примере реализован шлюз для веб приложений.

   - Web.Bff.StockControl - директория для шлюза веб приложений.
  
     1. tests - тесты.
     2. Web.StockControl.HttpAggregator - микросервис, который агрегирует все веб-запросы для последующего перенаправления с помощью Yarp.ReverseProxy и gRPC в конечные точки микросервисов бизнес-логики, которые в свою очередь защищены системой IdentityServer4.

2. BuildingBlocks - директория для связующих "блоков" приложения.

   - EventBus - директория для шин интеграционных событий.
    
     1. tests - тесты.
     2. EventBus - базовая библиотеку шины интеграционных событий, на основании которой можно реализовать нужную Вам шину, например Azure Bus или RabbitMQ и др. В текущем примере реализовна шина RabbitMQ.
     3. EventBusRabbitMQ - библиотека шины RabbitMQ с обменником недоставленных сообщений.
     4. IntegrationEventLogEF - библиотека журнала интеграционных событий. Благодаря данной библиотеке, которая в свою очередь предоставляет две таблицы БД, которые создаются в каждом микросервисе и хранят информацию об исходящих и входящих интеграционных событиях, достигается атомарность исходящих интеграционных событий и согласованность данных между микросервисами.

3. Services - директория для микросервисов бизнес логики и библиотек, используемых в этих микросервисах и web api микросервисов UI.

   - Common - содержит общие библиотеки для микросервисов бизнес-логики и web api микросервисов UI.
    
     1. Email.Service - библиотека для отправки писем на почту.  
     2. FileParser.Service - библиотека парсинга файлов. 
     3. Service.Common - библиотека которая агрегирует в себе другие общие библиотеки + содержит общие для микросервисов обработчики и модели, в том числе шину интеграционных событий.

   - FileStorage - директория микросервиса "файловое хранилище".
    
     1. tests - тесты.
     2. FileStorage.API - web api, которое предназначено только для добавления и удаления файлов. Сохранение данных в MongoDB и Redis

   - Identity - директория микросервиса "система аутентификации и авторизации".
    
     1. tests - тесты.
     2. Identity.API - web api
     3. Identity.API.BackgroundTasks - микросервис фоновых задач системы аутентификации и авторизации. Отвечает за публикацию и обработку недоставленных интеграционных событий системы аутентификации и авторизации.
     4. Identity.API.DAL - библиотека слоя доступа к данным, хранящимся в БД sql. 
     5. Identity.API.Domain - библиотека доменных моделей. 
     6. Identity.API.Models - библиотека "обслуживающих" моделей. 

   - Note - директория микросервиса "Заметки".
    
     1. tests - тесты.
     2. Note.API - web api
     3. Note.API.DAL - библиотека слоя доступа к данным, хранящимся в БД sql. 
     4. Note.API.Domain - библиотека доменных моделей. 
     5. Note.API.Models - библиотека "обслуживающих" моделей. 

   - Notification - директория микросервиса "Уведомления".
    
     1. tests - тесты.
     2. Notification.API - web api, включает в себя Hub signalR
     3. Notification.API.DAL - библиотека слоя доступа к данным, хранящимся в БД sql. 
     4. Notification.API.Domain - библиотека доменных моделей. 
     5. Notification.API.Models - библиотека "обслуживающих" моделей. 

   - PersonalCabinet - директория микросервиса "Личный кабинет".
    
     1. tests - тесты.
     2. PersonalCabinet.API - web api
     3. PersonalCabinet.API.DAL - библиотека слоя доступа к данным, хранящимся в БД sql. 
     4. PersonalCabinet.API.Domain - библиотека доменных моделей. 
     5. PersonalCabinet.API.Models - библиотека "обслуживающих" моделей. 

   - StockControl - директория микросервиса "Складской учет".
    
     1. tests - тесты.
     2. StockControl.API - web api
     3. StockControl.API.DAL - библиотека слоя доступа к данным, хранящимся в БД sql. 
     4. StockControl.API.Domain - библиотека доменных моделей. 
     5. StockControl.API.Models - библиотека "обслуживающих" моделей. 
     6. StockControl.API.BackgroundTasks - микросервис фоновых задач складского учета. Отвечает за публикацию и обработку недоставленных интеграционных событий системы складского учета.

4. UI - директория для микросервисов UI

   - StockControlSPA - микросервис SPA UI
     1. Proxy - настройки nginx.
     2. tests - тесты.
     3. WebStockControl.API - микросервис бэкенда, служит для предоставления конечных точек для микросервиса фронта
     4. wep-stock-control-spa - микросервис фронта