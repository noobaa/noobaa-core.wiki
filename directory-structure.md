# NooBaa Directory Structure Explained

This guide should serve as a general directory structure reference in the NooBaa project.

In general, NooBaa contains a few deliverables each with its own directory structure. The top-level directories in the project are:
* frontend - Contains the NooBaa frontend component, see [frontend](#frontend)
* gocode - Contains go code for the NooBaa operator and various CLI utilities, see [gocode](#gocode)
* src - Contains the Backend (server), agents (storage and endpoints), deployment code and tests code, see [src](#src)


## frontend (frontend)
_frontend_

The frontend component provides the GUI for the NooBaa system. Most of the code resides in the app folder, while assets and scaffolding provide ...

<main directories structure and convention>

#### app
_frontend/src/app_
Holds the management console web application code. The application code is mainly comprised of State Schema files (under _./schema_), State Reducers (under _./reducers_), UI Components (under _./components_), action related side effect processes (under _./epics_) and non state related services (under _./services_).
The folder is transpiled (using Babel.js) and bundled (using Browserify) into _/frontend.dist/app.js_ during the application build process. A .js.map map file is also generated to help with debugging.

#### lib
Holds third party libraries used by the management console runtime code. These libraries are installed using bower and are bundled into _frontend/dist/lib.js_ during the application build process. A .js.map map file is also generated to help with debugging.

#### assets
_frontend/src/assets_
Holds all the raw assets which are used in the management console building process (images, icons and fonts), the results of processing these assets are copied to the _frontend/dist/assets directory_.

#### scaffolding
_frontend/src/scaffolding_
Holds the implementation and templates for a scaffolding tool that ease the creation of new components in the management console application code base. The interactive tool can be launched using _/frontend/scaffold.sh_ and is used to scaffold UI Components, UI Modals and State Reducers including injection of registration code. 

## gocode
   * src/noobaa-operator - Contains NooBaa operator code

## src
_src_

The src directory is broken down according to functionality, its main directories are

#### agent
_src/agent_

This directory contains the agent (daemon) code. The agent is a container which can run several functions - storage, s3 endpoint, and functions endpoint. This directory contains the container code, the storage and functions endpoint.

#### api
_src/api_

This directory contains the jsons which describe the NooBaa RPC API. They are broken according to the "server" or component which handles their logic. So bucket_api for example would be implemented by the bucket_server component and will handle bucket creation, policy changes on a bucket, bucket data retrieval, etc.

#### deploy
_src/deploy_

deploy is a directory which mainly contains scripts and files related to various deployments of NooBaa. So dockerfile, RPM build, virtual appliance build, mongo schema upgrades, etc. can be found in this directory. 

#### endpoint
_src/endpoint_

endpoint contains the code the various endpoint NooBaa support. In this directory, you can find the code to the s3 endpoint, blob endpoint, and lambda functions endpoint.

#### hosted_agents
_src/hosted_agents_

hosted agents are the components which handle using API based resources (S3, GCP, Azure blob, etc.)

#### lambda_funcs
_src/lambda_funcs_

A few examples for existing lambda functions

#### native
_src/native_

This directory holds the native code implementation for a few components in the NooBaa system. In here the implementations for the NooBaa chunk encryption, inline dedup, agents n2n, third-party libraries, and various utilities can be found.

#### rpc
_src/rpc_

NooBaa's RPC layer implementation with its various transport options (TPC, WebSocket, n2n, etc.)

#### sdk
_src/sdk_

Serves as an API layer which runs on top of NooBaa's server, receives OPs from the various endpoints and prepare the requests for the internal NooBaa components.

#### server
_src/server_

This directory contains all the backend services of NooBaa. Content is broken down according to functionality

##### analytic_services 
_src/server/analytic_services_

Activity logs, Bucket statistics, IO statistics, Prometheus integration, and system usage.

#### bg_services
_src/server/bg_services_

Background services of the system: blocks reclaimer, cluster heartbeat, db cleaner, server monitor, stats collector etc.

##### common_services
_src/server/common_services_

Auth server and Debug server.

##### func_services
_src/server/func_services_

Functions (lambda) server

##### mongo_services
_src/server/mongo_services_

mongo monitor

##### node_services
_src/server/node_services_

Handling the Agents (Daemon) components in the system: nodes monitor, nodes aggregator, nodes client etc.

##### notifications
_src/server/notifications_

Alerts server, Events server and notifications dispatcher.

##### object_services
_src/server/object_services_

NooBaa internal mapping services. Write/Read/Rebuild and the object server

##### system_services
_src/server/system_services_

Various components in charge of handling configuration entities in the system. For example, bucket server, tier server, pool server etc.

##### utils
_src/server/utils_

Various server specific utils.

#### test
_src/test_

NooBaa's tests are located in this directory. 

#### tools
_src/tools_

Various tools (statistics, performance, analysis, etc.). See [Developers Guide](https://github.com/noobaa/noobaa-core/wiki/Developers-Guide) for more explanation on the NooBaa tests system.

#### upgrade
_src/upgrade_

Upgrade server and flow.

#### utils
_src/utils_

Various utils libraries used by the NooBaa components.


