# BillingEvent class
## Purpose
The class is intended for easy hanlding of PortaBilling events. External system provisioning framework (ESPF) is used for handle events and then call external system with webhooks. BillingEvent class authentificates the call, decodes data and dispach the event to the proper handling method with event data.

## Prerequisite
- Enable and configure ESPF
  - ESPF must be enabled according to [ESPF configuration handbook](https://www.portaone.com/handbook/index.htm#t=External_System_Provisioning%2FESPF_Configuration%2FESPF_Configuration.htm)
  - **IMPORTANT:** API version 1 must be set in ESPF configuration due of "simplified" API (aka V2) is not supported.
  - ESPF webhook address must be set properly.
  - The desired event set should be allowed and EvenSender handler must be enabled and subscribed for these events.
- setup and configure web-server to hanldle events
  - Web-server must be configured properly to accept webhook calls on the desired endpoint

## Usage
- Define the MyEvent class, extending BillingEvent and add a method for every event you want to handle. The metod name derived from the event name by removing "/" and camelcase it, except of starting wih DID and IP abreviatons. The full list of available events/method names is [[here|Event List]].
- Create the MyEvent class istance in the index.php on the desired endpoit, pass them username, pass, billing obhect and error handling flag
- Check the log on error/info/debug.

## Example
Assume you configure ESPF to sent your events to ``http://myeventserver/event/`` with username ``myuser`` and password ``mypass``. The server has PHP and the package installed. 
The project structure:
```
projectdirectory
  |--vendor
  |--lib
  |  |--MyEvent.php
  |--public
     |--event
        |--index.php
```
Web server root set to ``projectdirectory/public`` and index file ``index.php``. Composer configured for psr-4 autoload namespace MyApp from directory ``lib``. 

File MyEvent.php:
```

```
File index.php
```

```
