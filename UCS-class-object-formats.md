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
