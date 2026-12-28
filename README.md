# IOC Sweep Accelerator for Splunk

**Download:** [ioc-sweep-accelerator-for-splunk_110.tgz](https://github.com/zmour/ioc_sweep_accelerator_for_splunk/releases/latest)

Version 1.1.0 - Author: Ali Zemour (ali.zemour@gmail.com)

Searching a large IOC list over months with raw searches is slow and expensive. Every night this app writes one compact row per observable per day (IP, domain, URL, hash, e-mail, with data model, field, count, first and last seen) using `tstats` on the accelerated CIM data models, into the default `summary` index. A sweep then reads this summary instead of the raw data: 90 days of thousands of IOCs in seconds. Each hit drills down to the exact `tstats` search and can raise an ES finding.

## Installation
Install from Splunkbase (or *Apps > Install app from file*) on the search head. The app works right after installation: there is nothing to configure, every page detects the data it needs.

Requires **Splunk Enterprise Security** 7.x or 8.x (Splunk Cloud or Enterprise). ES 8 investigations are read and updated through the ES public REST API v2 (`missioncontrol/public/v2`); ES 7 notables through `notable_update`. CIM data models accelerated (Network Traffic, Web, Network Resolution, Email, Endpoint, Authentication).

## Pages
- **Overview**: KPIs, flow map sources → IOC types → data models
- **Sweep now**: ad hoc IOC list over 90 days
- **Hit detail**: exact data model events of one observable
- **Coverage**: summary coverage by day and data model
- **Watchlist**: your own IOCs

## How to use it
1. Check that the CIM data models are accelerated (*Coverage* shows them after the first night).
2. To fill the past, run *IOC Sweep - Build daily observable summary* by hand with a wider time range (e.g. -90d@d to @d).
3. Paste IOCs on *Sweep now*, or add them to the *Watchlist*.
4. Enable *IOC Sweep - Hit on an IOC seen in the last 24h* and add the ES *Notable* (finding), Email, Teams or ServiceNow action.

### Alerting
Every alert ships **disabled**. Open *Settings > Searches, reports, and alerts*, enable the ones you need and add actions:
- **Email**: built in, set the recipients.
- **Microsoft Teams**: use the built-in *Webhook* action with a Teams workflow URL.
- **ServiceNow event or incident**: install the *Splunk Add-on for ServiceNow* and add its *ServiceNow Event Integration* or *ServiceNow Incident Integration* action.

### Requirements and compatibility
Splunk Enterprise 9.2+ and Splunk Cloud Platform. The 3D flow map panel needs Dashboard Studio support for custom visualizations (Splunk Cloud 10.1.2507+ / Enterprise 10.2+); on older versions only that panel stays empty.

### Support
Developer supported. Contact: ali.zemour@gmail.com

## Third-party software
three.js (MIT), see LICENSES/three.js-LICENSE.txt.

## Release notes

### 1.1.0
- New icons.

## License

Apache-2.0. Bundled libraries keep their own license.
