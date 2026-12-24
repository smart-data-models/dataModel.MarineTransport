# dataModel.MarineTransport

### List of data models

The following entity types are available:
- [AisVessel](https://github.com/smart-data-models/dataModel.MarineTransport/blob/master/AisVessel/README.md). NGSI-LD schema for AisVessel entity, representing vessel AIS information from different AIS data-sources

- [Berth](https://github.com/smart-data-models/dataModel.MarineTransport/blob/master/Berth/README.md). This data model is intended to provide information about Berths. We define 'berth' to each stop of a ship during a PortCall, both for a port-facility (berth) and as an anchorage area. Each berth has a berthing time (estimated, planned, etc.), a lifecycle (estimated, requested, approved, etc.), an main activity during the stop (commercial operations, major repair, etc.) and a number of attributes described below. When commercial operations take place, an Operation entity will define the details of each commercial operation

- [Bollard](https://github.com/smart-data-models/dataModel.MarineTransport/blob/master/Bollard/README.md). This data model describes a bollard in a port facility, used for mooring vessels.

- [Booking](https://github.com/smart-data-models/dataModel.MarineTransport/blob/master/Booking/README.md). Provide the bookings electronic messaging description

- [Company](https://github.com/smart-data-models/dataModel.MarineTransport/blob/master/Company/README.md). This data model describes a company in a port

- [EdiCodeco](https://github.com/smart-data-models/dataModel.MarineTransport/blob/master/EdiCodeco/README.md). A message by which a terminal, depot, etc. confirms that the containers specified have been delivered or picked up by the inland carrier (road, rail or barge). This message can also be used to report internal terminal container movements (excluding loading and discharging the vessel) and to report the change in status of container(s) without those containers having physically been moved. See [UN/EDIFACT - CODECO](https://service.unece.org/trade/untdid/d19a/trmd/codeco_c.htm)

- [Facility](https://github.com/smart-data-models/dataModel.MarineTransport/blob/master/Facility/README.md). This data model describes a facility in a port, which may include berths, terminals, or other port infrastructure.

- [KeyVessel](https://github.com/smart-data-models/dataModel.MarineTransport/blob/master/KeyVessel/README.md). The data model is intended to provide information about key vessels that a port community must focus his work on next days. It allows to represent the properties of each vessel: static and dynamic information

- [MasterVessel](https://github.com/smart-data-models/dataModel.MarineTransport/blob/master/MasterVessel/README.md). The data model is intended to provide information about vessels. It allows to represent the properties of each vessel: static and dynamic information

- [Metocean](https://github.com/smart-data-models/dataModel.MarineTransport/blob/master/Metocean/README.md). This data model represents metocean information (meteorology + oceanography) for a given period and location. It supports both time-series measures and forecasts using points with observed data samples

- [NavigationSector](https://github.com/smart-data-models/dataModel.MarineTransport/blob/master/NavigationSector/README.md). This data model describes a navigation sector in a port, including geographic boundaries and operational details

- [Operation](https://github.com/smart-data-models/dataModel.MarineTransport/blob/master/Operation/README.md). This data model is intended to provide information about commercial operations made in a stop of a ship during a PortCall (Berth entity). An Operation is defined as the activities related to commercial operations that take in place during the berth. Each Operation has an entity and some operations can be made in the same berth (docked or anchorage), and are distinguished by its sequence number on time (operationRank)

- [Port](https://github.com/smart-data-models/dataModel.MarineTransport/blob/master/Port/README.md). The data model is intended to provide information about ports

- [PortAuthority](https://github.com/smart-data-models/dataModel.MarineTransport/blob/master/PortAuthority/README.md). The data model is intended to provide information about Port Authorities

- [PortCall](https://github.com/smart-data-models/dataModel.MarineTransport/blob/master/PortCall/README.md). This data model is intended to provide information about PortCalls (the visit of a ship to a port). It allows to represent the properties of each PortCall, including the visiting Vessel (partially loaded and referenced to Vessel entity for more info). On each attribute references related to elements of other well known standards are included. The data model is intended to provide the basic information about a PortCall, that is, the data relative to the arrival and the departure of the ship from the port, but not intermediate activities (berthing, operations, ...) that are defined in other linked entities (Berth, Operation, ...)

- [PortCallEvent](https://github.com/smart-data-models/dataModel.MarineTransport/blob/master/PortCallEvent/README.md). The data model is intended to provide information the events during the PortCall as defined by the international task force Port Call Optimization https://portcalloptimization.org/. It allows to represent almost all events that occur during a PortCall in a simple way. For each event, a context information can be added to inform of simple facts of the event, but the events must have public information only because they are created to improve the works of port community and each event will be sent to all stakeholders. Suggested format: urn:mrn:<oid>:portcalls:portcallevent:id:9999 x. 

- [Terminal](https://github.com/smart-data-models/dataModel.MarineTransport/blob/master/Terminal/README.md). This data model describes a terminal in a port as a join of facilities and ground, which can be used for various maritime operations.

- [TrackedManeuver](https://github.com/smart-data-models/dataModel.MarineTransport/blob/master/TrackedManeuver/README.md). TrackedManoeuvre entity coming from Tracked (Operation Tracking System). Tracked maneuver. The entityId follows the pattern mrn:urn:eshuv:pdph:Tracked:type:attr:value, where type=Manoeuvre and attr=manoeuvreCode

- [Vessel](https://github.com/smart-data-models/dataModel.MarineTransport/blob/master/Vessel/README.md). The data model is intended to provide information about vessels. It allows to represent the properties of each vessel: static and dynamic information



### Contributors
[Link](https://github.com/smart-data-models/dataModel.MarineTransport/blob/master/CONTRIBUTORS.yaml) to the 16 current contributors of the data models of this Subject.


### Contribution
You can raise an [issue](https://github.com/smart-data-models/dataModel.MarineTransport/issues) or submit your [PR](https://github.com/smart-data-models/dataModel.MarineTransport/pulls) on existing data models

### Stay up to date

Get the latest updates on the data models on [smartdatamodels.org](https://smartdatamodels.org).

Subscribe to the [newsletter](https://smartdatamodels.org/index.php/subscriptions-page/) to receive the updates by email.
