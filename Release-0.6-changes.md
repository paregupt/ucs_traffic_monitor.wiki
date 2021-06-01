UTM Collector changes

- Pulls class MgmtEntity to get the FI leadership of primary and subordinate
- Added location in BackplanePortStats

Front-end UI changes

- FI-A and FI-B show their leadership states - Primary or Subordinate
- Fixed the over-reporting of PAUSE frames in Locations dashboard
- Added new use-case for top 10 congested servers
- Edited the links to carry the current time range
- Edited the links to not open the new tab. Use browser functionality (middle-click or right click > open in new tab) if opening in a new tab is required.
- Improved calculation of total FC and Eth traffic on locations dashboard
- Added location filter in top-10 panels on Locations dashboard
- Added UTM version in the locations dashboard
- Removed horizontal bar charts in locations dashboard using Multistat panel. Now, the bar graphs use the native Grafana table gradient bars.
- Because of the above change, the locations dashboard bar graphs offer a compact design with more high-level visualization in less space.
- Fixed - Occasional showing of 0 as the total number of uplink and server ports on Locations dashboard.
- Added new bar charts with domain name, FI ID, and port name for Eth and FC errors on Locations dashboard. Also added the errors from Server ports.
- Error counters now use sum() instead of mean()
- Changes on Ingress Traffic Congestion:
  - Renamed the dashboard from Ingress Traffic Congestion to Congestion Monitoring
  - Deprecating the Chassis PAUSE frame monitoring dashboard. Migrated the use-cases to Congestion Monitoring dashboard
  - Added use-cases for top-10 congested ports, top-10 congested servers, and many more.
  - Updated the navigation on the other dashboards 