This page contains raw output of class objects as returned from a UCS domain.


## TopSystem
* One item per UCS domain.

```
Managed Object                  :       TopSystem
--------------
class_id                        :TopSystem
address                         :172.22.163.237
child_action                    :None
current_time                    :2020-07-16T12:37:59.927
descr                           :
dn                              :sys
ipv6_addr                       :::
mode                            :cluster
name                            :FI6248-28
owner                           :
rn                              :sys
sacl                            :None
site                            :
status                          :None
system_up_time                  :463:19:54:43
```

## NetworkElement
* Two items per UCS domain, one per FI

```
Managed Object                  :       NetworkElement
--------------
class_id                        :NetworkElement
admin_evac_state                :fill
admin_inband_if_state           :disable
child_action                    :None
diff_memory                     :352
dn                              :sys/switch-A
expected_memory                 :16500
flt_aggr                        :55834574848
force_evac                      :no
id                              :A
inband_if_gw                    :0.0.0.0
inband_if_ip                    :0.0.0.0
inband_if_mask                  :0.0.0.0
inband_if_vnet                  :0
inventory_status                :
min_active_fan                  :0
model                           :UCS-FI-6248UP
oob_if_gw                       :172.22.163.1
oob_if_ip                       :172.22.163.235
oob_if_mac                      :00:2A:6A:03:B2:E1
oob_if_mask                     :255.255.255.0
oper_evac_state                 :fill
operability                     :operable
revision                        :0
rn                              :switch-A
sacl                            :None
serial                          :SSI16450F6X
shutdown_fan_removeal           :no
status                          :None
thermal                         :ok
total_memory                    :16148
vendor                          :Cisco Systems, Inc.
```

## SwSystemStats
* Two items per UCS domain, one per FI

```
Managed Object                  :       SwSystemStats
--------------
class_id                        :SwSystemStats
child_action                    :None
correctable_parity_error        :not-applicable
correctable_parity_error_avg    :not-applicable
correctable_parity_error_max    :not-applicable
correctable_parity_error_min    :not-applicable
dn                              :sys/switch-A/sysstats
intervals                       :58982460
kernel_mem_free                 :1209
kernel_mem_free_avg             :1208
kernel_mem_free_max             :1209
kernel_mem_free_min             :1208
kernel_mem_total                :1502
kernel_mem_total_avg            :1502
kernel_mem_total_max            :1502
kernel_mem_total_min            :1502
load                            :0.260000
load_avg                        :0.203750
load_max                        :0.280000
load_min                        :0.120000
mem_available                   :12229
mem_available_avg               :12230
mem_available_max               :12234
mem_available_min               :12227
mem_cached                      :2114
mem_cached_avg                  :2111
mem_cached_max                  :2118
mem_cached_min                  :2109
rn                              :sysstats
sacl                            :None
status                          :None
suspect                         :no
thresholded                     :
time_collected                  :2020-07-16T12:47:13.498
update                          :393224
```

## FirmwareRunning
* Many items based on the number of HW components.

```
Managed Object                  :       FirmwareRunning
--------------
class_id                        :FirmwareRunning
child_action                    :None
deployment                      :system
dn                              :sys/mgmt/fw-system
inv_tag                         :nuova-ca-mgmt
package_version                 :
rn                              :fw-system
sacl                            :None
status                          :None
type                            :system
version                         :3.2(3c)

Managed Object                  :       FirmwareRunning
--------------
class_id                        :FirmwareRunning
child_action                    :None
deployment                      :system
dn                              :sys/switch-A/mgmt/fw-system
inv_tag                         :supca5000-system
package_version                 :
rn                              :fw-system
sacl                            :None
status                          :None
type                            :switch-software
version                         :5.0(3)N2(3.23b)
```

## FcPIo
* Many items, one per FC port

```
Managed Object                  :       FcPIo
--------------
class_id                        :FcPIo
admin_state                     :enabled
admin_transport                 :fc
aggr_port_id                    :0
chassis_id                      :N/A
child_action                    :None
dn                              :sys/switch-B/slot-1/switch-fc/port-32
encap                           :unknown
ep_dn                           :fabric/san/B/phys-slot-1-port-32
flt_aggr                        :4294967296
fsm_descr                       :
fsm_prev                        :nop
fsm_progr                       :100
fsm_rmt_inv_err_code            :none
fsm_rmt_inv_err_descr           :
fsm_rmt_inv_rslt                :
fsm_stage_descr                 :
fsm_stamp                       :never
fsm_status                      :nop
fsm_try                         :0
if_role                         :network
if_type                         :physical
is_breakout_xcvr                :no
is_port_channel_member          :no
lc                              :available
lic_gp                          :0
lic_state                       :license-ok
locale                          :
max_speed                       :8gbps
mode                            :n_proxy
model                           :
name                            :
oper_speed                      :indeterminate
oper_state                      :link-down
peer_aggr_port_id               :0
peer_chassis_id                 :N/A
peer_dn                         :
peer_port_id                    :0
peer_slot_id                    :0
port_capability                 :unknown
port_id                         :32
revision                        :0
rn                              :port-32
sacl                            :None
serial                          :
slot_id                         :1
state_qual                      :Link failure or not-connected
status                          :None
switch_id                       :B
transport                       :fc
ts                              :2020-07-16T12:51:30.754
type                            :san
unified_port                    :yes
usr_lbl                         :
vendor                          :
wwn                             :20:20:00:2A:6A:03:AF:80
xcvr_type                       :sfp
```

## FabricFcSanPc
* Many items, one per SAN Port-channel

```
Managed Object                  :       FabricFcSanPc
--------------
class_id                        :FabricFcSanPc
admin_speed                     :auto
admin_state                     :enabled
child_action                    :None
config_state                    :applied
config_status                   :applied
descr                           :
dn                              :fabric/san/A/pc-1
ep_dn                           :
flt_aggr                        :0
if_role                         :network
if_type                         :aggregation
locale                          :external
name                            :to-MDS9132T-1
oper_speed                      :48
oper_state                      :up
peer_dn                         :sys/switch-A/border-fc/pc-1
port_id                         :1
rn                              :pc-1
sacl                            :None
state_qual                      :
status                          :None
switch_id                       :A
transport                       :fc
type                            :san
warnings                        :
```

## FabricFcSanPcEp
* Many items, one per member port of a SAN port-channel.
* ep_dn conatins the dn of the physical FC port

```
Managed Object                  :       FabricFcSanPcEp
--------------
class_id                        :FabricFcSanPcEp
admin_speed                     :auto
admin_state                     :enabled
aggr_port_id                    :0
auto_negotiate                  :yes
chassis_id                      :N/A
child_action                    :None
dn                              :fabric/san/B/pc-5/ep-slot-1-port-17
ep_dn                           :sys/switch-B/slot-1/switch-fc/port-17
fill_pattern                    :arbff
flt_aggr                        :0
if_role                         :network
if_type                         :physical
lic_gp                          :0
lic_state                       :license-ok
locale                          :external
membership                      :up
name                            :
oper_state                      :up
oper_state_reason               :
peer_aggr_port_id               :0
peer_chassis_id                 :N/A
peer_dn                         :sys/switch-B/border-fc/ep-slot-1port-17
peer_port_id                    :0
peer_slot_id                    :0
port_id                         :17
rn                              :ep-slot-1-port-17
sacl                            :None
slot_id                         :1
status                          :None
switch_id                       :B
transport                       :fc
type                            :san
usr_lbl                         :
warnings                        :
```

## FcStats
* Many items, one per FC port.
* Separate items per physical ports and SAN port-channels.

```
Managed Object                  :       FcStats
--------------
class_id                        :FcStats
bytes_rx                        :0
bytes_rx_delta                  :0
bytes_rx_delta_avg              :0
bytes_rx_delta_max              :0
bytes_rx_delta_min              :0
bytes_tx                        :0
bytes_tx_delta                  :0
bytes_tx_delta_avg              :0
bytes_tx_delta_max              :0
bytes_tx_delta_min              :0
child_action                    :None
dn                              :sys/switch-B/slot-1/switch-fc/port-32/stats
intervals                       :58982460
packets_rx                      :0
packets_rx_delta                :0
packets_rx_delta_avg            :0
packets_rx_delta_max            :0
packets_rx_delta_min            :0
packets_tx                      :0
packets_tx_delta                :0
packets_tx_delta_avg            :0
packets_tx_delta_max            :0
packets_tx_delta_min            :0
rn                              :stats
sacl                            :None
status                          :None
suspect                         :no
thresholded                     :
time_collected                  :2020-07-16T13:22:10.756
update                          :131085

Managed Object                  :       FcStats
--------------
class_id                        :FcStats
bytes_rx                        :7078784096069768
bytes_rx_delta                  :4322593452
bytes_rx_delta_avg              :5970304905
bytes_rx_delta_max              :7301424208
bytes_rx_delta_min              :4210160380
bytes_tx                        :3345038915934116
bytes_tx_delta                  :4311947920
bytes_tx_delta_avg              :5939518424
bytes_tx_delta_max              :7242490204
bytes_tx_delta_min              :4200794964
child_action                    :None
dn                              :fabric/san/A/pc-1/stats
intervals                       :58982460
packets_rx                      :5696266184725
packets_rx_delta                :4998185
packets_rx_delta_avg            :6890897
packets_rx_delta_max            :8395702
packets_rx_delta_min            :4868818
packets_tx                      :3143728001317
packets_tx_delta                :4008789
packets_tx_delta_avg            :5519457
packets_tx_delta_max            :6730151
packets_tx_delta_min            :3905397
rn                              :stats
sacl                            :None
status                          :None
suspect                         :no
thresholded                     :
time_collected                  :2020-07-16T13:22:13.109
update                          :327693
```

## FcErrStats
* Many items, one per FC port.
* Separate items per physical ports and SAN port-channels.

```
Managed Object                  :       FcErrStats
--------------
class_id                        :FcErrStats
child_action                    :None
crc_rx                          :0
crc_rx_delta                    :0
crc_rx_delta_avg                :0
crc_rx_delta_max                :0
crc_rx_delta_min                :0
discard_rx                      :26
discard_rx_delta                :0
discard_rx_delta_avg            :0
discard_rx_delta_max            :0
discard_rx_delta_min            :0
discard_tx                      :1
discard_tx_delta                :0
discard_tx_delta_avg            :0
discard_tx_delta_max            :0
discard_tx_delta_min            :0
dn                              :fabric/san/B/pc-5/err-stats
intervals                       :58982460
link_failures                   :16
link_failures_delta             :0
link_failures_delta_avg         :0
link_failures_delta_max         :0
link_failures_delta_min         :0
rn                              :err-stats
rx                              :0
rx_delta                        :0
rx_delta_avg                    :0
rx_delta_max                    :0
rx_delta_min                    :0
sacl                            :None
signal_losses                   :0
signal_losses_delta             :0
signal_losses_delta_avg         :0
signal_losses_delta_max         :0
signal_losses_delta_min         :0
status                          :None
suspect                         :no
sync_losses                     :2
sync_losses_delta               :0
sync_losses_delta_avg           :0
sync_losses_delta_max           :0
sync_losses_delta_min           :0
thresholded                     :txDeltaMin
time_collected                  :2020-07-16T13:25:10.754
too_long_rx                     :0
too_long_rx_delta               :0
too_long_rx_delta_avg           :0
too_long_rx_delta_max           :0
too_long_rx_delta_min           :0
too_short_rx                    :0
too_short_rx_delta              :0
too_short_rx_delta_avg          :0
too_short_rx_delta_max          :0
too_short_rx_delta_min          :0
tx                              :0
tx_delta                        :0
tx_delta_avg                    :0
tx_delta_max                    :0
tx_delta_min                    :0
update                          :196612
```
## EtherPIo
* Many items, one per Eth port

```
Managed Object                  :       EtherPIo
--------------
class_id                        :EtherPIo
admin_state                     :enabled
admin_transport                 :ether
aggr_port_id                    :0
chassis_id                      :N/A
child_action                    :None
dn                              :sys/switch-B/slot-1/switch-ether/port-16
encap                           :unknown
ep_dn                           :fabric/lan/B/phys-slot-1-port-16
flt_aggr                        :0
fsm_descr                       :
fsm_prev                        :nop
fsm_progr                       :100
fsm_rmt_inv_err_code            :none
fsm_rmt_inv_err_descr           :
fsm_rmt_inv_rslt                :
fsm_stage_descr                 :
fsm_stamp                       :never
fsm_status                      :nop
fsm_try                         :0
if_role                         :network
if_type                         :physical
is_breakout_xcvr                :no
is_port_channel_member          :no
lc                              :available
lic_gp                          :0
lic_state                       :license-ok
locale                          :external
mac                             :00:2A:6A:03:AF:97
mode                            :trunk
model                           :
name                            :
non_c_r4                        :no
oper_speed                      :1gbps
oper_state                      :up
peer_aggr_port_id               :0
peer_chassis_id                 :N/A
peer_dn                         :
peer_port_id                    :0
peer_slot_id                    :0
port_capability                 :unknown
port_id                         :16
revision                        :0
rn                              :port-16
sacl                            :None
serial                          :
slot_id                         :1
state_qual                      :
status                          :None
switch_id                       :B
transport                       :ether
ts                              :2020-07-16T13:27:30.753
type                            :lan
unified_port                    :yes
usr_lbl                         :
vendor                          :
xcvr_type                       :1000baset
```
## FabricEthLanPc
* Many items, per one LAN Port-channel.

```
Managed Object                  :       FabricEthLanPc
--------------
class_id                        :FabricEthLanPc
admin_speed                     :10gbps
admin_state                     :enabled
auto_negotiate                  :yes
bandwidth                       :20
child_action                    :None
descr                           :
dn                              :fabric/lan/B/pc-14
ep_dn                           :
flow_ctrl_policy                :default
flt_aggr                        :0
if_role                         :network
if_type                         :aggregation
lacp_policy_name                :default
locale                          :external
name                            :N5548UP-3_PC14
oper_lacp_policy_name           :org-root/lacp-default
oper_speed                      :10gbps
oper_state                      :up
overlapping_vlans               :
peer_dn                         :sys/switch-B/border-eth/pc-14
port_id                         :14
rn                              :pc-14
sacl                            :None
state_qual                      :
status                          :None
switch_id                       :B
transport                       :ether
type                            :lan
vlan_status                     :ok
warnings                        :
```



## FabricEthLanPcEp
* Many items, one per member port of a LAN port-channel.
* ep_dn conatins the dn of the physical port

```
Managed Object                  :       FabricEthLanPcEp
--------------
class_id                        :FabricEthLanPcEp
admin_state                     :enabled
aggr_port_id                    :0
auto_negotiate                  :yes
chassis_id                      :N/A
child_action                    :None
dn                              :fabric/lan/B/pc-14/ep-slot-1-port-13
ep_dn                           :sys/switch-B/slot-1/switch-ether/port-13
eth_link_profile_name           :default
flt_aggr                        :0
if_role                         :network
if_type                         :physical
lic_gp                          :0
lic_state                       :license-ok
locale                          :external
membership                      :up
name                            :
oper_eth_link_profile_name      :fabric/lan/eth-link-prof-default
oper_state                      :up
oper_state_reason               :
peer_aggr_port_id               :0
peer_chassis_id                 :N/A
peer_dn                         :sys/switch-B/border-eth/ep-slot-1port-13
peer_port_id                    :0
peer_slot_id                    :0
port_id                         :13
rn                              :ep-slot-1-port-13
sacl                            :None
slot_id                         :1
status                          :None
switch_id                       :B
transport                       :ether
type                            :lan
udld_oper_state                 :unknown
usr_lbl                         :to_N5548UP-3_1/126
warnings                        :
```

## EtherRxStats or EtherTxStats
* Many items, one per Eth port and port-channel interface
* Contains items for FI ports, FEX ports and IOM ports. DNs:

```
sys/chassis-1/slot-1/host/port-31/rx-stats
fabric/lan/B/pc-14/rx-stats
sys/switch-B/slot-1/switch-ether/port-16/rx-stats
```

```
Managed Object                  :       EtherRxStats
--------------
class_id                        :EtherRxStats
broadcast_packets               :2706608
broadcast_packets_delta         :11
broadcast_packets_delta_avg     :2
broadcast_packets_delta_max     :17
broadcast_packets_delta_min     :0
child_action                    :None
dn                              :fabric/lan/B/pc-14/rx-stats
intervals                       :58982460
jumbo_packets                   :0
jumbo_packets_delta             :0
jumbo_packets_delta_avg         :0
jumbo_packets_delta_max         :0
jumbo_packets_delta_min         :0
multicast_packets               :26853402
multicast_packets_delta         :49
multicast_packets_delta_avg     :47
multicast_packets_delta_max     :79
multicast_packets_delta_min     :32
rn                              :rx-stats
sacl                            :None
status                          :None
suspect                         :no
thresholded                     :
time_collected                  :2020-07-16T13:41:10.754
total_bytes                     :3742460822
total_bytes_delta               :8424
total_bytes_delta_avg           :7210
total_bytes_delta_max           :13478
total_bytes_delta_min           :3174
total_packets                   :29654826
total_packets_delta             :60
total_packets_delta_avg         :52
total_packets_delta_max         :96
total_packets_delta_min         :32
unicast_packets                 :91305
unicast_packets_delta           :0
unicast_packets_delta_avg       :0
unicast_packets_delta_max       :0
unicast_packets_delta_min       :0
update                          :65549
```
## EtherErrStats
* Many items, one per Eth port and port-channel interface
* Contains items for FI ports, FEX ports and IOM ports. DNs:

```
sys/chassis-1/slot-1/host/port-31/err-stats
fabric/lan/B/pc-14/err-stats
sys/switch-B/slot-1/switch-ether/port-16/err-stats
```

```
Managed Object                  :       EtherErrStats
--------------
class_id                        :EtherErrStats
align                           :0
align_delta                     :0
align_delta_avg                 :0
align_delta_max                 :0
align_delta_min                 :0
child_action                    :None
deferred_tx                     :0
deferred_tx_delta               :0
deferred_tx_delta_avg           :0
deferred_tx_delta_max           :0
deferred_tx_delta_min           :0
dn                              :sys/chassis-1/slot-1/host/port-31/err-stats
fcs                             :0
fcs_delta                       :0
fcs_delta_avg                   :0
fcs_delta_max                   :0
fcs_delta_min                   :0
int_mac_rx                      :0
int_mac_rx_delta                :0
int_mac_rx_delta_avg            :0
int_mac_rx_delta_max            :0
int_mac_rx_delta_min            :0
int_mac_tx                      :0
int_mac_tx_delta                :0
int_mac_tx_delta_avg            :0
int_mac_tx_delta_max            :0
int_mac_tx_delta_min            :0
intervals                       :58982460
out_discard                     :0
out_discard_delta               :0
out_discard_delta_avg           :0
out_discard_delta_max           :0
out_discard_delta_min           :0
rcv                             :0
rcv_delta                       :0
rcv_delta_avg                   :0
rcv_delta_max                   :0
rcv_delta_min                   :0
rn                              :err-stats
sacl                            :None
status                          :None
suspect                         :no
thresholded                     :xmitDeltaMin
time_collected                  :2020-07-16T13:50:13.108
under_size                      :0
under_size_delta                :0
under_size_delta_avg            :0
under_size_delta_max            :0
under_size_delta_min            :0
update                          :393226
xmit                            :0
xmit_delta                      :0
xmit_delta_avg                  :0
xmit_delta_max                  :0
xmit_delta_min                  :0
```
## EtherLossStats
* Many items, one per Eth port and port-channel interface
* Contains items for FI ports, FEX ports and IOM ports. DNs:

```
sys/chassis-1/slot-1/host/port-31/loss-stats
fabric/lan/B/pc-14/loss-stats
sys/switch-B/slot-1/switch-ether/port-16/loss-stats
```

```
Managed Object                  :       EtherLossStats
--------------
class_id                        :EtherLossStats
carrier_sense                   :0
carrier_sense_delta             :0
carrier_sense_delta_avg         :0
carrier_sense_delta_max         :0
carrier_sense_delta_min         :0
child_action                    :None
dn                              :fabric/lan/B/pc-14/loss-stats
excess_collision                :0
excess_collision_delta          :0
excess_collision_delta_avg      :0
excess_collision_delta_max      :0
excess_collision_delta_min      :0
giants                          :0
giants_delta                    :0
giants_delta_avg                :0
giants_delta_max                :0
giants_delta_min                :0
intervals                       :58982460
late_collision                  :0
late_collision_delta            :0
late_collision_delta_avg        :0
late_collision_delta_max        :0
late_collision_delta_min        :0
multi_collision                 :0
multi_collision_delta           :0
multi_collision_delta_avg       :0
multi_collision_delta_max       :0
multi_collision_delta_min       :0
rn                              :loss-stats
sacl                            :None
single_collision                :0
single_collision_delta          :0
single_collision_delta_avg      :0
single_collision_delta_max      :0
single_collision_delta_min      :0
sqe_test                        :0
sqe_test_delta                  :0
sqe_test_delta_avg              :0
sqe_test_delta_max              :0
sqe_test_delta_min              :0
status                          :None
suspect                         :no
symbol                          :0
symbol_delta                    :0
symbol_delta_avg                :0
symbol_delta_max                :0
symbol_delta_min                :0
thresholded                     :
time_collected                  :2020-07-16T13:53:10.754
update                          :131082
```

## FabricDceSwSrvPc
* Many items, one per port-channel between FI and FEX/IOM

```
Managed Object                  :       FabricDceSwSrvPc
--------------
class_id                        :FabricDceSwSrvPc
admin_state                     :enabled
chassis_id                      :1
child_action                    :None
descr                           :
dn                              :fabric/server/sw-B/pc-1153
ep_dn                           :
flt_aggr                        :0
if_role                         :server
if_type                         :aggregation
locale                          :internal
name                            :
oper_speed                      :25gbps
oper_state                      :up
peer_dn                         :sys/chassis-1/slot-2/fabric-pc/pc-1153
port_id                         :1153
rn                              :pc-1153
sacl                            :None
state_qual                      :none
status                          :None
switch_id                       :B
transport                       :dce
type                            :lan

```

## FabricDceSwSrvPcEp
* Many items, one per member of a port-channel between FI and IOM/FEX.
* The port-channel members are reported by FabricDceSwSrvPc
* Member port DN is reported by ep_dn

```
Managed Object                  :       FabricDceSwSrvPcEp
--------------
class_id                        :FabricDceSwSrvPcEp
admin_state                     :enabled
aggr_port_id                    :0
auto_negotiate                  :yes
chassis_id                      :1
child_action                    :None
dn                              :fabric/server/sw-B/pc-1153/ep-slot-1-port-68
ep_dn                           :sys/switch-B/slot-1/switch-ether/port-68
flt_aggr                        :0
if_role                         :server
if_type                         :physical
lic_gp                          :676800
lic_state                       :license-graceperiod
locale                          :internal
membership                      :up
name                            :
oper_state                      :up
oper_state_reason               :
peer_aggr_port_id               :0
peer_chassis_id                 :N/A
peer_dn                         :sys/chassis-1/slot-2/fabric-pc/pc-1153/ep-slot-2-port-7
peer_port_id                    :7
peer_slot_id                    :2
port_id                         :68
rn                              :ep-slot-1-port-68
sacl                            :None
slot_id                         :1
status                          :None
switch_id                       :B
transport                       :ether
type                            :lan
usr_lbl                         :

```

## AdaptorVnicStats
* Many items, one per vNIC and vHBA.
* Same class for vNIC and vHBA. See below different DNs for Eth and FC.

```
sys/chassis-1/blade-8/adaptor-1/host-eth-112/vnic-stats
sys/chassis-1/blade-1/adaptor-1/host-fc-3/vnic-stats
```

```
Managed Object                  :       AdaptorVnicStats
--------------
class_id                        :AdaptorVnicStats
bytes_rx                        :42136
bytes_rx_delta                  :0
bytes_rx_delta_avg              :0
bytes_rx_delta_max              :0
bytes_rx_delta_min              :0
bytes_tx                        :0
bytes_tx_delta                  :0
bytes_tx_delta_avg              :0
bytes_tx_delta_max              :0
bytes_tx_delta_min              :0
child_action                    :None
dn                              :sys/chassis-1/blade-8/adaptor-1/host-fc-2/vnic-stats
dropped_rx                      :0
dropped_rx_delta                :0
dropped_rx_delta_avg            :0
dropped_rx_delta_max            :0
dropped_rx_delta_min            :0
dropped_tx                      :0
dropped_tx_delta                :0
dropped_tx_delta_avg            :0
dropped_tx_delta_max            :0
dropped_tx_delta_min            :0
errors_rx                       :0
errors_rx_delta                 :0
errors_rx_delta_avg             :0
errors_rx_delta_max             :0
errors_rx_delta_min             :0
errors_tx                       :0
errors_tx_delta                 :0
errors_tx_delta_avg             :0
errors_tx_delta_max             :0
errors_tx_delta_min             :0
intervals                       :58982460
packets_rx                      :229
packets_rx_delta                :0
packets_rx_delta_avg            :0
packets_rx_delta_max            :0
packets_rx_delta_min            :0
packets_tx                      :0
packets_tx_delta                :0
packets_tx_delta_avg            :0
packets_tx_delta_max            :0
packets_tx_delta_min            :0
rn                              :vnic-stats
sacl                            :None
status                          :None
suspect                         :no
thresholded                     :
time_collected                  :2020-07-16T13:57:25.304
update                          :196611
```

## AdaptorHostEthIf
* Many items, one per vNIC
* AdaptorVnicStats has all the stats. AdaptorHostEthIf has all the meta-data. 
* name of the vNIC is available here. Connected it to AdaptorVnicStats using rn.

```
Managed Object                  :       AdaptorHostEthIf
--------------
class_id                        :AdaptorHostEthIf
admin_state                     :enabled
boot_dev                        :enabled
cdn_name                        :
chassis_id                      :N/A
child_action                    :None
discovery                       :absent
dn                              :sys/chassis-1/blade-8/adaptor-1/host-eth-1
ep_dn                           :
flt_aggr                        :0
fsm_descr                       :
fsm_prev                        :nop
fsm_progr                       :100
fsm_rmt_inv_err_code            :none
fsm_rmt_inv_err_descr           :
fsm_rmt_inv_rslt                :
fsm_stage_descr                 :
fsm_stamp                       :never
fsm_status                      :nop
fsm_try                         :0
host_port                       :NONE
id                              :1
if_role                         :server
if_type                         :virtual
lc                              :allocated
link_state                      :up
locale                          :
mac                             :00:25:B5:0A:00:0E
model                           :UCSB-MLOM-40G-01
mtu                             :1500
name                            :vNIC-A1
oper_qualifier_reason           :N/A
oper_state                      :unknown
operability                     :operable
order                           :1
original_mac                    :00:00:00:00:00:00
pci_addr                        :06:00.0
pci_func                        :0
pci_slot                        :0
peer_chassis_id                 :N/A
peer_dn                         :sys/chassis-1/slot-1/host/port-29
peer_port_id                    :0
peer_slot_id                    :0
perf                            :unknown
pf_dn                           :
port_id                         :1
power                           :unknown
presence                        :equipped
purpose                         :general
revision                        :0
rn                              :host-eth-1
sacl                            :None
serial                          :FCH18327CDN
side                            :left
slot_id                         :0
status                          :None
switch_id                       :A
thermal                         :unknown
transport                       :ether
type                            :
vendor                          :Cisco Systems Inc
virtualization_preference       :NONE
vnic_dn                         :org-root/ls-M3-8/ether-vNIC-A1
voltage                         :unknown
```

## AdaptorHostFcIf
* Many items, one per vHBA
* AdaptorVnicStats has all the stats. AdaptorHostFcIf has all the meta-data. 
* name of the vHBA is available here. Connected it to AdaptorVnicStats using rn.

```
Managed Object                  :       AdaptorHostFcIf
--------------
class_id                        :AdaptorHostFcIf
admin_state                     :enabled
boot_dev                        :disabled
cdn_name                        :
chassis_id                      :N/A
child_action                    :None
discovery                       :absent
dn                              :sys/chassis-1/blade-8/adaptor-1/host-fc-4
ep_dn                           :
flt_aggr                        :0
fsm_descr                       :
fsm_prev                        :nop
fsm_progr                       :100
fsm_rmt_inv_err_code            :none
fsm_rmt_inv_err_descr           :
fsm_rmt_inv_rslt                :
fsm_stage_descr                 :
fsm_stamp                       :never
fsm_status                      :nop
fsm_try                         :0
host_port                       :NONE
id                              :4
if_role                         :server
if_type                         :virtual
lc                              :allocated
link_state                      :up
locale                          :
max_data_field_size             :2048
model                           :UCSB-MLOM-40G-01
name                            :vHBA-B2
node_wwn                        :20:00:00:25:B5:0A:00:3F
oper_qualifier_reason           :N/A
oper_state                      :unknown
operability                     :operable
order                           :8
original_node_wwn               :00:00:00:00:00:00:00:00
original_wwn                    :00:00:00:00:00:00:00:00
pci_addr                        :0d:00.0
pci_func                        :0
pci_slot                        :7
peer_chassis_id                 :N/A
peer_dn                         :sys/chassis-1/slot-2/host/port-29
peer_port_id                    :0
peer_slot_id                    :0
perf                            :unknown
pers_bind                       :disabled
port_id                         :4
power                           :unknown
presence                        :equipped
purpose                         :general
revision                        :0
rn                              :host-fc-4
sacl                            :None
serial                          :FCH18327CDN
side                            :right
slot_id                         :0
status                          :None
switch_id                       :B
thermal                         :unknown
transport                       :fc
type                            :
vendor                          :Cisco Systems Inc
vnic_dn                         :org-root/ls-M3-8/fc-vHBA-B2
voltage                         :unknown
wwn                             :20:00:00:25:B5:0B:00:1F
```

## DcxVc
* Many items, one per vNIC/vHBA.
* Not all items are relevant. There are many with name dynamic-vf-** that do not mean much to a user.
* This class is used to calculate pinning between a vNIC/vHBA and FI uplink port.

```
Managed Object                  :       DcxVc
--------------
class_id                        :DcxVc
admin_state                     :enabled
border_aggr_port_id             :0
border_port_id                  :16
border_slot_id                  :1
border_vfc_id                   :0
cdp                             :disabled
child_action                    :None
cookie                          :0
cos                             :any
derived_from_id                 :0
dn                              :sys/chassis-1/blade-8/fabric-A/path-1/vc-3051
encap                           :virtual
fcoe_id                         :0
flt_aggr                        :0
forge_mac                       :allow
id                              :3051
inst_type                       :manual
lc                              :allocated
link_state                      :up
lldp                            :
locale                          :
mac_register_mode               :only-native-vlan
mon_traf_dir                    :rx
name                            :
oper_border_aggr_port_id        :0
oper_border_port_id             :16
oper_border_slot_id             :1
oper_state                      :active
peer_id                         :0
prot_state                      :no-protection
qos_policy_dn                   :
qos_policy_id                   :none
rn                              :vc-3051
role                            :server
sacl                            :None
state                           :Unknown
state_qual                      :
status                          :None
switch_id                       :A
tag                             :0
transport                       :ether
type                            :
uplink_fail_action              :link-down
vnic                            :vNIC-A1

```
## EtherServerIntFIo
* Many items, one per backplane port between FEX and rack-mount server or between chassis IOM and blade server.

```
Managed Object                  :       EtherServerIntFIo
--------------
class_id                        :EtherServerIntFIo
admin_speed                     :10gbps
admin_state                     :enabled
aggr_port_id                    :0
chassis_id                      :1
child_action                    :None
dn                              :sys/chassis-1/slot-1/host/port-26
encap                           :unknown
ep_dn                           :sys/chassis-1/slot-1/host/pc-1297
flt_aggr                        :0
fsm_descr                       :
fsm_prev                        :nop
fsm_progr                       :100
fsm_rmt_inv_err_code            :none
fsm_rmt_inv_err_descr           :
fsm_rmt_inv_rslt                :
fsm_stage_descr                 :
fsm_stamp                       :never
fsm_status                      :nop
fsm_try                         :0
if_role                         :server
if_type                         :physical
locale                          :server
mac                             :88:5A:92:B9:C2:87
mac_addr                        :00:00:00:00:00:00
mode                            :unknown
model                           :
name                            :
ns_size                         :0
oper_border_aggr_port_id        :0
oper_border_port_id             :0
oper_border_slot_id             :0
oper_state                      :admin-down
peer_aggr_port_id               :0
peer_chassis_id                 :N/A
peer_dn                         :sys/chassis-1/blade-7/adaptor-2/ext-eth-1
peer_encap                      :consolidated
peer_port_id                    :1
peer_slot_id                    :7
port_id                         :26
revision                        :0
rn                              :port-26
sacl                            :None
serial                          :
slot_id                         :1
state_qual                      :Administratively down
status                          :None
switch_id                       :A
transport                       :dce
ts                              :1969-12-31T16:00:00.000
type                            :lan
user_recovery_operation         :none
vendor                          :
xcvr_type                       :unknown
```

## EtherServerIntFIoPc
* Many items, one per port-channel between FEX and rack-mount server or chassis IOM and blade server

```
Managed Object                  :       EtherServerIntFIoPc
--------------
class_id                        :EtherServerIntFIoPc
chassis_id                      :1
child_action                    :None
dn                              :sys/chassis-1/slot-1/host/pc-1297
ep_dn                           :
flt_aggr                        :0
if_role                         :server
if_type                         :aggregation
locale                          :internal
name                            :
oper_speed                      :20gbps
oper_state                      :failed
peer_dn                         :sys/chassis-1/blade-7/fabric-A/pc-1297
port_id                         :1297
rn                              :pc-1297
sacl                            :None
state_qual                      :No operational members
status                          :None
switch_id                       :A
transport                       :ether
type                            :lan
```

## EtherServerIntFIoPcEp
* Many items, one per member port of a port-channel reported by EtherServerIntFIoPc.
* ep_dn contains the DN of the member physical port.

```
Managed Object                  :       EtherServerIntFIoPcEp
--------------
class_id                        :EtherServerIntFIoPcEp
admin_state                     :enabled
aggr_port_id                    :0
chassis_id                      :1
child_action                    :None
dn                              :sys/chassis-1/slot-1/host/pc-1297/ep-slot-1-port-26
ep_dn                           :sys/chassis-1/slot-1/host/port-26
if_role                         :server
if_type                         :physical
locale                          :external
membership                      :down
name                            :
peer_aggr_port_id               :0
peer_chassis_id                 :N/A
peer_dn                         :sys/chassis-1/blade-7/adaptor-2/ext-eth-1
peer_port_id                    :1
peer_slot_id                    :7
port_id                         :26
rn                              :ep-slot-1-port-26
sacl                            :None
slot_id                         :1
status                          :None
switch_id                       :A
transport                       :
type                            :lan

```

## FabricPathEp
* Many items, many per port.
* Helps to find mapping between IOM backplane port and FI server ports.
* Probably the most complicated peace of the puzzle. 

```
Managed Object                  :       FabricPathEp
--------------
class_id                        :FabricPathEp
aggr_port_id                    :0
c_type                          :mux-fabric
chassis_id                      :1
child_action                    :None
diag_lldp_transmit              :no
dn                              :sys/chassis-1/fabric-B/path-8/ep-mux-fabric
ep_dn                           :sys/chassis-1/slot-2/fabric/port-8
if_role                         :network
if_type                         :physical
locale                          :chassis
name                            :
peer_aggr_port_id               :0
peer_chassis_id                 :N/A
peer_dn                         :
peer_mac                        :00:00:00:00:00:00
peer_port_id                    :33
peer_slot_id                    :2
port_group_role                 :none
port_id                         :8
rn                              :ep-mux-fabric
sacl                            :None
side                            :right
slot_id                         :2
status                          :None
switch_id                       :B
transport                       :ether
type                            :lan
```

## ComputeBlade
* Many items, one per blade server

```
Managed Object                  :       ComputeBlade
--------------
class_id                        :ComputeBlade
admin_power                     :policy
admin_state                     :in-service
asset_tag                       :
assigned_to_dn                  :
association                     :none
availability                    :unavailable
available_memory                :57344
chassis_id                      :1
check_point                     :deep-checkpoint
child_action                    :None
conn_path                       :A,B
conn_status                     :
descr                           :
discovery                       :retry
discovery_status                :
dn                              :sys/chassis-1/blade-7
flt_aggr                        :562967133356037
fsm_descr                       :Soft-reset server 1/7(FSM:sam:dme:ComputePhysicalCmosReset)
fsm_flags                       :sam:dme:ComputePhysicalAssociate:qos-config,sam:dme:ComputePhysicalCmosReset:always,sam:dme:ComputePhysicalCmosReset:power-
on,sam:dme:ComputePhysicalDiskZoningInventory:disk-zoning-config
fsm_prev                        :CmosResetPreSanitize
fsm_progr                       :0
fsm_rmt_inv_err_code            :1002
fsm_rmt_inv_err_descr           :no connection to MC endpoint
fsm_rmt_inv_rslt                :end-point-unavailable
fsm_stage_descr                 :Preparing to check hardware configuration server 1/7(FSM-STAGE:sam:dme:ComputePhysicalCmosReset:PreSanitize)
fsm_stamp                       :2020-07-16T14:25:35.304
fsm_status                      :CmosResetPreSanitize
fsm_try                         :2
int_id                          :128106
kmip_fault                      :no
kmip_fault_description          :
lc                              :discovered
lc_ts                           :1969-12-31T16:00:00.000
local_id                        :
low_voltage_memory              :regular-voltage
managing_inst                   :A
memory_speed                    :1333
mfg_time                        :2012-07-07T01:00:00.000
model                           :UCSB-B200-M3
name                            :
num_of40_g_adaptors_with_old_fw :0
num_of40_g_adaptors_with_unknown_fw:0
num_of_adaptors                 :1
num_of_cores                    :12
num_of_cores_enabled            :12
num_of_cpus                     :2
num_of_eth_host_ifs             :0
num_of_fc_host_ifs              :0
num_of_threads                  :24
[X]operSolutionStackType        :none
oper_power                      :on
oper_pwr_trans_src              :software_mcserver
oper_qualifier                  :compute-inoperable
oper_qualifier_reason           :N/A
oper_state                      :inoperable
operability                     :operable
original_uuid                   :ec3ffcef-7608-48ac-8217-8354f857164b
part_number                     :73-13217-07
policy_level                    :0
policy_owner                    :local
presence                        :mismatch-identity-unestablishable
revision                        :0
rn                              :blade-7
sacl                            :None
scaled_mode                     :none
serial                          :FCH1627719X
server_id                       :1/7
slot_id                         :7
status                          :None
storage_oper_qualifier          :unknown
total_memory                    :57344
usr_lbl                         :
uuid                            :ec3ffcef-7608-48ac-8217-8354f857164b
vendor                          :Cisco Systems Inc
vid                             :V02

```

## ComputeRackUnit
* Many items, one per rack-mount server.
* Simular to ComputeBlade but for rack-servers.

```
Managed Object                  :       ComputeRackUnit
--------------
class_id                        :ComputeRackUnit
admin_power                     :policy
admin_state                     :in-service
asset_tag                       :
assigned_to_dn                  :org-root/ls-Rack1
association                     :associated
availability                    :unavailable
available_memory                :524288
check_point                     :discovered
child_action                    :None
conn_path                       :A,B
conn_status                     :A,B
descr                           :
discovery                       :complete
discovery_status                :
dn                              :sys/rack-unit-1
enclosure_id                    :0
fan_speed_config_status         :FAN POLICY OVERRIDE - Card(s) 'Intel X520-DA2 10 Gbps 2 port NIC, Cisco UCS (SN100) 2.5 800 GB NVMe based PCIe SSD, Cisco UCS (SN100) 2.5 800 GB NVMe based PCIe SSD' present
fan_speed_policy_fault          :no
flt_aggr                        :562949953486850
fsm_descr                       :
fsm_flags                       :
fsm_prev                        :TurnupSuccess
fsm_progr                       :100
fsm_rmt_inv_err_code            :none
fsm_rmt_inv_err_descr           :
fsm_rmt_inv_rslt                :
fsm_stage_descr                 :
fsm_stamp                       :2020-07-09T03:22:43.813
fsm_status                      :nop
fsm_try                         :0
id                              :1
int_id                          :864148
kmip_fault                      :no
kmip_fault_description          :Unavailable
lc                              :discovered
lc_ts                           :1970-01-01T00:00:00.000
local_id                        :
low_voltage_memory              :regular-voltage
managing_inst                   :A
memory_speed                    :2133
mfg_time                        :2015-12-12T00:00:00.000
model                           :UCSC-C220-M4S
name                            :
num_of40_g_adaptors_with_old_fw :0
num_of40_g_adaptors_with_unknown_fw:0
num_of_adaptors                 :2
num_of_cores                    :20
num_of_cores_enabled            :20
num_of_cpus                     :2
num_of_eth_host_ifs             :5
num_of_fc_host_ifs              :0
num_of_threads                  :40
oper_power                      :on
oper_pwr_trans_src              :software_mcserver
oper_qualifier                  :
oper_qualifier_reason           :N/A
oper_state                      :ok
operability                     :operable
original_uuid                   :380024db-6409-48b3-88d9-fd2f85722f02
part_number                     :74-12502-01
physical_security               :chassis-close
policy_level                    :0
policy_owner                    :local
presence                        :equipped
revision                        :0
rn                              :rack-unit-1
sacl                            :None
serial                          :FCH1951V007
server_id                       :1
slot_id                         :0
status                          :None
storage_oper_qualifier          :unknown
total_memory                    :524288
usr_lbl                         :
uuid                            :380024db-6409-48b3-88d9-fd2f85722f02
vendor                          :Cisco Systems Inc
version_holder                  :yes
veth_status                     :A,B
vid                             :0
```

## MgmtEntity
* Two items per UCS domain, one per FI

```
Managed Object                  :       MgmtEntity
--------------
class_id                        :MgmtEntity
chassis1                        :FOX1510GLCQ
chassis2                        :FOX1550GB7D
chassis3                        :
chassis_device_io_state1        :ok
chassis_device_io_state2        :ok
chassis_device_io_state3        :unknown
child_action                    :None
dn                              :sys/mgmt-entity-A
ha_failure_reason               :none
ha_readiness                    :ready
ha_ready                        :yes
id                              :A
lead_id_for_auto_install        :None
leadership                      :primary
mgmt_services_state             :up
problems                        :haReady,leadership,membership,umbilical,versionMismatch
rn                              :mgmt-entity-A
sacl                            :None
ssh_auth_keys_csum              :a962f4933cffe267ae7a7fb3d8aae9fc
ssh_auth_keys_size              :225
ssh_key_status                  :matched
ssh_root_pub_key_csum           :cd6b528702d89391ecd293192c1885c6
ssh_root_pub_key_size           :225
state                           :up
status                          :None
umbilical_state                 :full
version_mismatch                :no
```