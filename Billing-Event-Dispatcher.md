# BillingEventDispatcher class
## Purpose
The class is the same as [[Billing Event]] but dispatch events over HTTP(s) endpoints instead of process it. Dispatch is based on route map and allows any event be dispatched to more than one endpoint. There no any other criteria/filtering on data field, so it is discretion of the endpoint to handle event or return 404.

This allows to create multiple applications to handle billing events instead of put all business-logic into one class.

## Use
Use about the same as [[Billing Event]] class (read first), but routing map should be supplied as the fist argument of class constructor. You may extend the class to set parameters or use it as is.

The route map is an array of mappings, each contain array ```events``` for the list of events to route with wildmask suppport and ```target``` string with URL to dispatch into. Wildcard '*' will be expanded to any content between '/'separators but will NOT match miltiple levels. It be replaced with '''[^/]+''' regex pattern, so test it in any regex tester. If an event included to more than one record, multiple event calls to be done in parallel and the best return code (lowest one) returned to the billing. 

Route map sample
```
$map = [
    [
        'events' => ['Customer/New', 'Connection/*'],
        'target' => 'http://someserver/somepath'
    ],
    [
        'events' => ['*/ZeroAvailableFunds', '*/AvailableFundsAppear'],
        'target' => 'http://otherserver/otherpath'
    ],

];
```

Dispatcher will transparently pass auth credentials.

## Example

Assuming the same setup as described in [[Billing Event]] example, dispatching HTTP endpoint should point to the next php file:
```
<?php
require '../../vendor/autoload.php';

//define routing map
$map = [
    [
        'events' => ['Customer/New', 'Connection/*'],
        'target' => 'http://someserver/somepath'
    ],
    [
        'events' => ['*/ZeroAvailableFunds', '*/AvailableFundsAppear'],
        'target' => 'http://otherserver/otherpath'
    ],

];

// define credentials to check (should match what you set in the billing config)
$account = [
    'user' => 'testuser',
    'password' => 'testkey'
];

//Run dispatcher
$event = new \Portaone\BillingEventDispatcher(
        $map,
        $account,
        new \Monolog\Logger('Dispatcher', [new \Monolog\Handler\StreamHandler('/var/log/event-dispatcher.log', \Monolog\Logger::DEBUG)]),
        true
);
