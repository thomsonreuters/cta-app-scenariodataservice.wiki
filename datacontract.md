# Scenario DataService for Compass Test Automation
[Readme](https://git.sami.int.thomsonreuters.com/compass/cta-app-scenariodataservice/blob/master/README.md) | [Rest API](restapi) | [DataModel](datamodel) | [DataContract](datacontract) | [Document](document) | [Sequence Diagrams](sequencdiagram)

## Scenario data contract
[creation](#creation)

### creation:
```javascript
{
    "id": String,
    "nature": {
        "type": "scenarios",
        "quality": "creation"
      },
    "payload": {
        "id": String
        "name": String
        "description": String
        "scopetested": String
        "testsuiteId": id(TestSuite)
        "configurationId": id(Configuration)
        "pendingtimeout": Long
        "runningtimeout": Long
        "schedule": String
        "scheduled": Boolean
        "afterhandlers": [id(AfterHandlers)]
    }
}
```
