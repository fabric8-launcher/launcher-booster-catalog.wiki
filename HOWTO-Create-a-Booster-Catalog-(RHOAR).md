# RHOAR Booster Catalog

First read the [Generic page](HOWTO-Create-a-Booster-Catalog-(Generic)) on how to set up a Booster catalog. It will explain the basic requirements for a Booster Catalog. This page will explain the RHOAR-specific extensions to the generic format.

### Catalog Metadata

The repository must have a `metadata.json` file in the root containing a list of the supported missions and runtimes along with their human-readable names. This is what it should look like:

```json
{
    "missions":[
        {"id": "MISSION_ID", "name": "MISSION_NAME"},
        ...
    ],
    "runtimes":[
        {"id": "RUNTIME_ID", "name": "RUNTIME_NAME", "icon": "ICON_URL_OR_DATA"},
        ...
    ]
}
```

Where each of the fields have the following function:

* `MISSION_ID` is an identifier for a Mission. This must be the same as the folder name used to contain all the missions in the Booster Catalog folder structure (see below)!
* `MISSION_NAME` is a short human-readable name for display purposes in the Launcher UI
* `RUNTIME_ID` is an identifier for a Runtime. This must be the same as the folder name used to contain all the runtimes in the Booster Catalog folder structure (see below)!
* `RUNTIME_NAME` is a short human-readable name for display purposes in the Launcher UI
* `ICON_URL_OR_DATA` is either a URL to an image or a `data:image` value containing actual image data to be used for display purposes in the Launcher UI

An example of such a `metadata.json` might be (removed icon data):

```json
{
    "missions":[
        {"id": "configmap", "name":"Externalized Configuration"},
        {"id": "crud", "name":"CRUD"},
        {"id": "health-check", "name":"Health Check"},
        {"id": "rest-http", "name":"REST API Level 0"},
        {"id": "rest-http-secured", "name":"Secured"},
        {"id": "circuit-breaker", "name":"Circuit Breaker"}
    ],
    "runtimes":[
        {"id": "wildfly-swarm", "name":"WildFly Swarm", "icon": "..."},
        {"id": "vert.x", "name":"Eclipse Vert.x", "icon": "..."},
        {"id": "spring-boot", "name":"Spring Boot", "icon": "..."},
        {"id": "nodejs", "name": "Node.js", "icon": "..."}
    ]
}
```

IMPORTANT: If a new mission or runtime is introduced, you MUST change the `metadata.json` file too. 

### Catalog Structure

This repository is organized by `{mission}/{runtime}/booster.yaml` or  `{mission}/{runtime}/{version}/{name}.yaml` depending if your booster supports runtime versions or not. In the example below we can see a "health-check" Mission with two Runtimes, one for "nodejs" and one for "spring-boot", where the NodeJS has no specific versions and the Spring Boot one has two: "community" and "redhat":

![image](https://user-images.githubusercontent.com/778793/35563419-df981036-05b6-11e8-9ba0-61821b2086f5.png)

### Booster Descriptor

As mentioned above in the Catalog Structure, for each Booster we create a YAML file in the respective `{mission}/{runtime}` (or  `{mission}/{runtime}/{version}`) directory named `booster.yaml`. In it should/can be all the information described in the [Generic page](HOWTO-Create-a-Booster-Catalog-(Generic)#booster-descriptor), but on top of that we have extra information we can put in the `metadata` section:

Name   | Description 
------ | -----------
metadata/version/name | If the Booster supports versions then this is the name that will be shown in the UI
metadata/runsOn | (Optional) A single cluster type or a list of cluster types where this booster can run. A type can be prefixed with `!` to negate the option: the booster will _not_ run on clusters of that type. Special values `all` and `none` indicate the booster will run everywhere or nowhere respectively. Important: when using the `!` to negate you _must_ surround it and the cluster type name with double quotes.
metadata/buildProfile | (Optional) The Maven profile that should be activated in the booster's `pom.xml` file
