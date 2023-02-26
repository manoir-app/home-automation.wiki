# List of NATS messages

## Mesh
|Message|Handled by|Description|
|---|---|---|
|system.mesh.globalscenario.changed|Erza||
|system.mesh.globalscenario.set|Erza||
|*erza*.getmeshinfos|Erza||

### Logging
|Message|Handled by|Description|
|---|---|---|
|system.mesh.log|Erza|A message have to be added to the Log|


## Users

|Message|Handled by|Description|
|---|---|---|
|users.presence.activity|Erza|An activity with an impact on users presences have occured (such as a login)|
|users.presence.changed|Erza|The presence status for a user have changed|

## Home automation

### Smart home devices


### Automations

|Message|Handled by|Description|
|---|---|---|
|system.triggers.change|Erza|A trigger have been updated|
|homeautomation.scenario.contentupdated|Erza|Content of a home automation scene has been updated|

## Settings
|Message|Handled by|Description|
|---|---|---|
|system.integration.list.changed|Erza||
|system.integration.instances.changed|Erza||
|system.extensions.create|Gaia||
|system.extensions.restart|Gaia||
|system.extensions.terminate|Gaia||

## Config as Code
|Message|Handled by|Description|
|---|---|---|
|sources.changed|Erza|Source repository of configuration data has been updated by a user commit|

## Agent specific messages

### Gaia

|Message|Handled by|Description|
|---|---|---|
|*gaia*.refresh-reverse-proxy|Gaia|Configuration data for FRP have been changed, restart FRP|
|*gaia*.refresh-certificate|Gaia|Local certificates have been updated. _Change the certificate in K8s config data_|
|*gaia*.deployments|Gaia||
