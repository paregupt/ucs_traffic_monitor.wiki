# UTM 0.4

Big thanks to @jon-ae, @IanSJones, @kebrant, @privaldi and Art.

## Changes
* Support for UCS mini
* Support for S-series servers connected to FEX
* Added -vvvv option to enable raw dump of incoming data from UCS - Enhanced debugging.
* Improved DB schema. Uniform notation of peer, peer_type and peer_port.
* Uplink port utilization graphs in %
* Server port utilization graphs in %
* Top 10 port for RX/TX traffic for FC/Eth 
* Top 10 servers for RX/TX traffic for FC/Eth 
* Updated tables panels for Grafana 7 format
* Updated Stats panels for Grafana 7 format
* Updated descriptions of panels
* Fixed color coding of description panels (stopped working after disabling sanitize html flag)
* Load-balance use-cases on UCS domain traffic dashboard for FC and Eth
* Graph panel legends changed default from avg and curr to peak and avg. This is configurable if you wish to change it back.
* No dependency on enabling javascript in grafana anymore. More security. Added alternative approach. Don't need to sanitize html anymore.
* Navigation menu at the top
* Changed color scheme
* Improved top panel (removed table/cell boundaries)

### Todo
* Revisit description for PAUSE frames
* Enabling alerting on % utilization of FI ports
* Revisit description of all panels
* Time-series view of inventory, status, etc.

## Dependency:
* Grafana v7.1
* Multistat panel 1.4.1.