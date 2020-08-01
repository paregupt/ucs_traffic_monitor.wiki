# UTM 0.4

Big thanks to the community, especially @jon-ae, @IanSJones, @kebrant, @privaldi and Art.


## Changes
Total - 25

### New use-cases
1. Uplink port utilization graphs in %
   1. Thresholds set at 60% (warning) and 80% (critical) port utilization
1. Uplink port utilization - consolidated tabular view.
1. Server port utilization graphs in %
   1. Thresholds set at 60% (warning) and 80% (critical) port utilization
1. Server port utilization - consolidated tabular view.
1. Top 10 port for RX/TX traffic for FC/Eth 
1. Top 10 servers for RX/TX traffic for FC/Eth 
1. Load-balance use-cases on UCS domain traffic dashboard for FC and Eth
1. Graph panel legends changed default from avg and curr to peak and avg. This is configurable if you wish to change it back.
1. Variables for Database name ($db) and Retention Policy ($rp).
   1. Getting ready for configurable data roll up and retention policy.
1. Time-series view of inventory, status, etc.

### Other UI Enhancements
1. Improved Documentation - Added conceptual drawings like UCS Architectural diagram, PAUSE frame monitoring, etc.
1. Updated tables panels for Grafana 7 format
1. Updated Stats panels for Grafana 7 format
1. Updated descriptions of all panels
1. Fixed color coding of description panels (<span> stopped working after disabling sanitize html flag)
1. Improved Security - No dependency on enabling Javascript in Grafana anymore. Added alternative approach for images. Don't need to sanitize html anymore.
1. Simple navigation via menu at the top
1. Modern color scheme
1. Improved panel at the top of the page (removed table/cell boundaries)
1. fc_data_rate - New variables to account for 85% data rate utilization of FC ports
1. Optimized the loading time of the point-in-time graphs by using reduced time window.

### Receiver Enhancements
1. Support for UCS mini
1. Support for S-series servers connected to FEX
1. Added -vvvv option to enable raw dump of incoming data from UCS - Enhanced debugging.
1. Improved DB schema. Uniform notation of peer, peer_type and peer_port.

## Dependency:
* Grafana v7.1
* Multistat panel 1.4.1.