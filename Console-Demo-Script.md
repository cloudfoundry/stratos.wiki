Reference script to use when giving a demo of the Console.

# Console Demo

Starting state of the system:

* Registered and connected our primary CF https://hcf.hsc.stacktest.io
* Registered and connected our primary HCE endpoint https://hce.hscdemo.stacktest.io
* Register a GitHub PAT

Start on the App-Wall screen while doing the intro.

## Intro
* The Stackato Console allows Administrators and Developers to visually interact with other Stackato Services.
* In particular, Cloud Foundry endpoints and applications.
* (Basic architecture) The front-end is written in Angularjs and interacts with services via a Go backend.
* Endpoints info and user tokens are stored in a small Postgres DB.
* Like other Stackato services the Console runs as pods in Kubernetes and is deployed, managed and upgraded via HSM.
* (General design) Discreet collapsible side navigation to maximise use of space. (If on small laptop screen, collapse navbar for the rest of demo)

## Dive-in

1. Endpoints dashboard
 * Administrators register endpoints for developers to use (demo adding the hscdemo CF https://hcf.hscdemo.stacktest.io)
 * Developers connect to these endpoints using their own credentials (connect to newly added CF)
 * In addition to CF and HCE endpoints, VCSes registered in Code Engine will also appear on the dashboard. This allows developers to connect the Console to VCS servers using their Personal Access Token. (Show the manage tokens screen)

1. Applications
 * Grid + list view
 * Sorting
 * Search by name
 * Filter by Endpoint/Org/Space
 * Overall it should be quick and easy to locate your apps even if you have lots

1. Drill into an app
 * Summary shows interesting metadata from CF (memory usage out of allocated etc.)
 * Log Stream
 * Operations: stop, restart (while on the log stream tab, perform a stop then start and show that the stream not only  shows stdout from the app but also logging from diego-cell)
 * Add routes + bind services
 * CLI: in case you miss the CLIs, we show you a few context-aware CLI commands
 * Skip pipeline as Phani should cover that

1. Rich UI to manage CF
 * CRUD operations on Org and Space
 * Admins can manage user roles

## What’s next (NOT in 4.1) (demo these if time allows)
 * HSM integration (view catalogue, trigger updates etc.)
 * Kubernetes metrics
 * Cloud Foundry Firehose

