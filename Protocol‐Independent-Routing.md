### Exam Objectives

- Static, aggregate, and generated routes
- Martian addresses
- Routing instances, including routing information base (RIB) (also known as routing table) group
- Load balancing
- Filter-based forwarding


#### Static routes

Static routes are used in a networking environment for multiple purposes, including a default route for the autonomous system (AS) and as routes to customer or management networks. Unlike dynamic routing protocols, you manually configure the routing information provided by static routes on each router or multilayer switch in the network.

Starting state on `r1`
```
anton@r1> show interfaces descriptions                          
Interface       Admin Link Description
ge-0/0/0        up    up   Link from R1 to R2 - primary
ge-0/0/2        up    up   Link from R1 to R2 - secondary

anton@r1> show interfaces terse | match "ge-0/0/[02].0|lo0.0"   
ge-0/0/0.0              up    up   inet     10.0.0.1/24     
ge-0/0/2.0              up    up   inet     10.20.20.1/24   
lo0.0                   up    up   inet     10.100.100.1

anton@r1> show route table inet.0   

inet.0: 5 destinations, 5 routes (5 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

10.0.0.0/24        *[Direct/0] 00:03:36
                    >  via ge-0/0/0.0
10.0.0.1/32        *[Local/0] 00:03:36
                       Local via ge-0/0/0.0
10.20.20.0/24      *[Direct/0] 00:03:36
                    >  via ge-0/0/2.0
10.20.20.1/32      *[Local/0] 00:03:36
                       Local via ge-0/0/2.0
10.100.100.1/32    *[Direct/0] 00:03:36
                    >  via lo0.0
```

##### Scenario 1 - 'simple static route'

##### **Basic Next-Hop**:

All configuration for static routes occurs at the [edit routing-options] level of the hierarchy. A basic static route consists of a destination prefix and its associated next hop.

*Configuration*
```
anton@r1# show | compare 
[edit]
+  routing-options {
+      static {
+          route 10.100.100.2/32 next-hop 10.0.0.2;
+      }
+  }

[edit]
```

```
anton@r1# run show route 10.100.100.2 exact 

inet.0: 4 destinations, 4 routes (4 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

10.100.100.2/32    *[Static/5] 00:00:16
                    >  to 10.0.0.2 via ge-0/0/0.0
                    
```

##### Scenario 2 - 'qualified next-hop'

##### **Qualified Next-Hop**:

With qualified next-hop, you can specify multiple next-hops for the same destination, each with different properties such as preference, weight, or color. This allows for more granular control over how traffic is routed to a destination.

The default preference value of static routes is 5. This preference makes them more likely to be active than OSPF, IS-IS, or BGP for matching prefixes. Use this option to increase the value of the static routes to prefer other sources of routing information.

*Configuration*
```
anton@r1# show | compare 
[edit]
+  routing-options {
+      static {
+          route 10.100.100.2/32 {
+              next-hop 10.0.0.2;
+              qualified-next-hop 10.20.20.2 {
+                  preference 6;
+              }
+          }
+    
```

In the sample configuration shown, the 10.0.0.2 next hop assumes the default static route preference of 5, whereas the qualified 10.20.20.2 next hop uses the defined route preference of 6. All traffic using this static route uses the 10.0.0.2 next hop unless it becomes unavailable. 

```
anton@r1> show route 10.100.100.2 exact    

inet.0: 6 destinations, 7 routes (6 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

10.100.100.2/32    *[Static/5] 00:00:19
                    >  to 10.0.0.2 via ge-0/0/0.0
                    [Static/6] 00:00:19
                    >  to 10.20.20.2 via ge-0/0/2.0
```

Static routes remain in the routing table until you remove them or until they become inactive. One possible scenario in which a static route becomes inactive is when the IP address used as the next hop becomes unreachable.

To test the qualified next-hop we can shutdown 'primary' interface on `r1`:
```
anton@r1# run show interfaces descriptions    
Interface       Admin Link Description
ge-0/0/0        down  down Link from R1 to R2 - primary
ge-0/0/2        up    up   Link from R1 to R2 - secondary

[edit]
anton@r1# run show route                      

inet.0: 5 destinations, 5 routes (5 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

10.0.0.1/32        *[Local/0] 00:00:11
                       Reject
10.20.20.0/24      *[Direct/0] 00:00:33
                    >  via ge-0/0/2.0
10.20.20.1/32      *[Local/0] 00:00:33
                       Local via ge-0/0/2.0
10.100.100.1/32    *[Direct/0] 01:56:09
                    >  via lo0.0
10.100.100.2/32    *[Static/6] 00:00:33
                    >  to 10.20.20.2 via ge-0/0/2.0
```

##### Static Route Default Options

If no options are defined at the lower more specific hierarchy level the static routes will inherit the default options. 
Following options can be applied at the [routing-options static defaults] hierarchy:
```
[edit routing-options static defaults]
anton@r1# set ?
Possible completions:
  active               Remove inactive route from forwarding table
+ apply-groups         Groups from which to inherit configuration data
+ apply-groups-except  Don't inherit configuration data from these groups
> as-path              Autonomous system path
> color                Color (preference) value
> color2               Color (preference) value 2
+ community            BGP community identifier
  install              Install route into forwarding table
  longest-match        Always use longest prefix match to resolve next hops
> metric               Metric value
> metric2              Metric value 2
> metric3              Metric value 3
> metric4              Metric value 4
  no-install           Don't install route into forwarding table
  no-longest-match     Don't always use longest prefix match to resolve next hops
  no-readvertise       Don't mark route as eligible to be readvertised
  no-resolve           Don't allow resolution of indirectly connected next hops
  no-retain            Don't always keep route in forwarding table
  passive              Retain inactive route in forwarding table
> preference           Preference value
> preference2          Preference value 2
  readvertise          Mark route as eligible to be readvertised
  resolve              Allow resolution of indirectly connected next hops
  retain               Always keep route in forwarding table
> tag                  Tag string
> tag2                 Tag string 2
[edit routing-options static defaults]
```

For example lets set the default route preference at the defaults hierarchy and also at the route level:
*Configuration*
```
anton@r1# edit routing-options static 

[edit routing-options static]
anton@r1# show 
defaults {
    preference 14;
}
route 10.100.100.2/32 {
    next-hop 10.0.0.2;
    qualified-next-hop 10.20.20.2;
    preference 10;
}
route 0.0.0.0/0 next-hop 10.0.0.2;

[edit routing-options static]
```

```
anton@r1# run show route protocol static                 

inet.0: 7 destinations, 7 routes (7 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

0.0.0.0/0          *[Static/14] 00:01:36
                    >  to 10.0.0.2 via ge-0/0/0.0
10.100.100.2/32    *[Static/10] 00:04:23
                       to 10.0.0.2 via ge-0/0/0.0
                    >  to 10.20.20.2 via ge-0/0/2.0
```

#### Aggregate and generated routes

Aggregate routes allow you to combine groups of routes with common addresses into a single entry. By combining routes into a single entry, you can decrease the number of route advertisements sent by your device, thus decreasing the size of the routing tables maintained by neighboring devices. A second advantage of advertising a single route prefix that represents all other internal route prefixes is that internal routing instabilities can be hidden from external peers.

You configure aggregate routes at the [edit routing-options] hierarchy level. An aggregate route consists of a destination summary prefix that represents more specific routes, also known as contributing routes. Aggregate routes become active in the routing table when at least one of the contributing routes for the aggregate is also active in the routing table.

By default, the software assigns aggregate routes a route preference of 130 and a next-hop value of reject. If the system advertising the aggregate route receives a packet destined to an IP address within the aggregate route but a more specific route does not exist, the software drops the packet and sends an ICMP message back to the source device. You can modify the default route preference and next-hop type.

##### Scenario 1 - 'aggregated routes'

We will split 172.20.0.0/24 into /29s and assign them to Lo0 on R3
*Configuration*
```
anton@r3# show | compare 
[edit interfaces lo0 unit 0 family inet]
        address 10.100.100.3/32 { ... }
+       address 172.20.0.1/29;
+       address 172.20.0.9/29;
+       address 172.20.0.17/29;
+       address 172.20.0.25/29;
+       address 172.20.0.33/29;
+       address 172.20.0.41/29;
+       address 172.20.0.249/29;
+       address 172.20.0.241/29;
+       address 172.20.0.233/29;
```

This is the current routing table on `r3`
```
anton@r3# run show route table inet.0 

inet.0: 21 destinations, 21 routes (21 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

10.0.1.0/24        *[Direct/0] 00:05:55
                    >  via ge-0/0/1.0
10.0.1.3/32        *[Local/0] 00:05:55
                       Local via ge-0/0/1.0
10.100.100.3/32    *[Direct/0] 00:05:55
                    >  via lo0.0
172.20.0.0/29      *[Direct/0] 00:00:11
                    >  via lo0.0
172.20.0.1/32      *[Local/0] 00:00:11
                       Local via lo0.0
172.20.0.8/29      *[Direct/0] 00:00:11
                    >  via lo0.0
172.20.0.9/32      *[Local/0] 00:00:11
                       Local via lo0.0
172.20.0.16/29     *[Direct/0] 00:00:11
                    >  via lo0.0
172.20.0.17/32     *[Local/0] 00:00:11
                       Local via lo0.0
172.20.0.24/29     *[Direct/0] 00:00:11
                    >  via lo0.0
172.20.0.25/32     *[Local/0] 00:00:11
                       Local via lo0.0
172.20.0.32/29     *[Direct/0] 00:00:11
                    >  via lo0.0
172.20.0.33/32     *[Local/0] 00:00:11
                       Local via lo0.0
172.20.0.40/29     *[Direct/0] 00:00:11
                    >  via lo0.0
172.20.0.41/32     *[Local/0] 00:00:11
                       Local via lo0.0
172.20.0.232/29    *[Direct/0] 00:00:11
                    >  via lo0.0
172.20.0.233/32    *[Local/0] 00:00:11
                       Local via lo0.0
172.20.0.240/29    *[Direct/0] 00:00:11
                    >  via lo0.0
172.20.0.241/32    *[Local/0] 00:00:11
                       Local via lo0.0
172.20.0.248/29    *[Direct/0] 00:00:11
                    >  via lo0.0
172.20.0.249/32    *[Local/0] 00:00:11
                       Local via lo0.0
```

When aggregating the routes we need to find the closest subnet that will cover all/most of the required routes:

Options are: 

*Overly broad aggregation can lead to routing anomalies*
172.20.0.0/26 - will cover the following: 172.20.0.1 - 62 
172.20.0.224/27 -  will cover the following: 172.20.0.225 - 254

or:

172.20.0.0/27 - will cover the following: 172.20.0.1 - 30
172.20.0.240/28  - will cover the following: 172.20.0.241 - 254
*Configuration*
```
anton@r3# show | compare 
[edit routing-options aggregate]
+ route 172.20.0.0/27;
+ route 172.20.0.240/28;

[edit routing-options aggregate]
```


```
anton@r3> show route table inet.0 

inet.0: 23 destinations, 23 routes (23 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

10.0.1.0/24        *[Direct/0] 00:30:43
                    >  via ge-0/0/1.0
10.0.1.3/32        *[Local/0] 00:30:43
                       Local via ge-0/0/1.0
10.100.100.3/32    *[Direct/0] 00:30:43
                    >  via lo0.0
172.20.0.0/27      *[Aggregate/130] 00:00:17
                       Reject
172.20.0.0/29      *[Direct/0] 00:24:59
                    >  via lo0.0
172.20.0.1/32      *[Local/0] 00:24:59
                       Local via lo0.0
172.20.0.8/29      *[Direct/0] 00:24:59
                    >  via lo0.0
172.20.0.9/32      *[Local/0] 00:24:59
                       Local via lo0.0
172.20.0.16/29     *[Direct/0] 00:24:59
                    >  via lo0.0
172.20.0.17/32     *[Local/0] 00:24:59
                       Local via lo0.0
172.20.0.24/29     *[Direct/0] 00:24:59
                    >  via lo0.0
172.20.0.25/32     *[Local/0] 00:24:59
                       Local via lo0.0
172.20.0.32/29     *[Direct/0] 00:24:59
                    >  via lo0.0
172.20.0.33/32     *[Local/0] 00:24:59
                       Local via lo0.0
172.20.0.40/29     *[Direct/0] 00:24:59
                    >  via lo0.0
172.20.0.41/32     *[Local/0] 00:24:59
                       Local via lo0.0
172.20.0.232/29    *[Direct/0] 00:24:59
                    >  via lo0.0
172.20.0.233/32    *[Local/0] 00:24:59
                       Local via lo0.0
172.20.0.240/28    *[Aggregate/130] 00:00:17
                       Reject
172.20.0.240/29    *[Direct/0] 00:24:59
                    >  via lo0.0
172.20.0.241/32    *[Local/0] 00:24:59
                       Local via lo0.0
172.20.0.248/29    *[Direct/0] 00:24:59
                    >  via lo0.0
172.20.0.249/32    *[Local/0] 00:24:59
                       Local via lo0.0

```

You can see the contributing routes to the aggregate:
```
anton@r3> show route table inet.0 protocol aggregate detail 

inet.0: 23 destinations, 23 routes (23 active, 0 holddown, 0 hidden)
172.20.0.0/27 (1 entry, 1 announced)
        *Aggregate Preference: 130
                Next hop type: Reject, Next hop index: 0
                Address: 0x78992b4
                Next-hop reference count: 4, key opaque handle: 0x0, non-key opaque handle: 0x0
                State: <Active Int Ext>
                Age: 4:08 
                Validation State: unverified 
                Task: Aggregate
                Announcement bits (1): 0-KRT 
                AS path: I  (LocalAgg)
                Flags:                  Depth: 0        Active
                AS path list:
                AS path: I Refcount: 8
                Contributing Routes (8):
                        172.20.0.0/29 proto Direct
                        172.20.0.1/32 proto Local
                        172.20.0.8/29 proto Direct
                        172.20.0.9/32 proto Local
                        172.20.0.16/29 proto Direct
                        172.20.0.17/32 proto Local
                        172.20.0.24/29 proto Direct
                        172.20.0.25/32 proto Local
                Thread: junos-main 

172.20.0.240/28 (1 entry, 1 announced)
        *Aggregate Preference: 130
                Next hop type: Reject, Next hop index: 0
                Address: 0x78992b4
                Next-hop reference count: 4, key opaque handle: 0x0, non-key opaque handle: 0x0
                State: <Active Int Ext>
                Age: 4:08 
                Validation State: unverified 
                Task: Aggregate
                Announcement bits (1): 0-KRT 
                AS path: I  (LocalAgg)
                Flags:                  Depth: 0        Active
                AS path list:
                AS path: I Refcount: 4
                Contributing Routes (4):
                        172.20.0.240/29 proto Direct
                        172.20.0.241/32 proto Local
                        172.20.0.248/29 proto Direct
                        172.20.0.249/32 proto Local
                Thread: junos-main 
```


##### Scenario 2 - aggregated routes redistribution

Although OSPF is not covered in this lab we will set up a quick OSPF between `r2` and `r3` and redistribute the aggregate to see the results

*Configuration*
```
anton@r2# run show configuration | match ospf | display set 
set policy-options policy-statement CONNECTED-TO-OSPF from protocol direct
set policy-options policy-statement CONNECTED-TO-OSPF then accept
set protocols ospf area 0.0.0.0 interface ge-0/0/1.0
set protocols ospf export CONNECTED-TO-OSPF
```

*Configuration*
```
anton@r3# run show configuration | match ospf | display set 
set policy-options policy-statement AGGREGATE-TO-OSPF from protocol aggregate
set policy-options policy-statement AGGREGATE-TO-OSPF then accept
set protocols ospf area 0.0.0.0 interface ge-0/0/1.0
set protocols ospf export AGGREGATE-TO-OSPF
```


```
anton@r2> show ospf neighbor          
Address          Interface              State           ID               Pri  Dead
10.0.1.3         ge-0/0/1.0             Full            10.100.100.3     128    37

anton@r2> show route protocol ospf    

inet.0: 10 destinations, 10 routes (10 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

172.20.0.0/27      *[OSPF/150] 00:00:41, metric 0, tag 0
                    >  to 10.0.1.3 via ge-0/0/1.0
172.20.0.240/28    *[OSPF/150] 00:00:41, metric 0, tag 0
                    >  to 10.0.1.3 via ge-0/0/1.0
224.0.0.5/32       *[OSPF/10] 00:04:04, metric 1
                       MultiRecv

mgmt_junos.inet.0: 3 destinations, 3 routes (3 active, 0 holddown, 0 hidden)

inet6.0: 1 destinations, 1 routes (1 active, 0 holddown, 0 hidden)

anton@r2> 
```


```
anton@r3> show route protocol ospf 

inet.0: 27 destinations, 27 routes (27 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

10.0.0.0/24        *[OSPF/150] 00:02:34, metric 0, tag 0
                    >  to 10.0.1.2 via ge-0/0/1.0
10.20.20.0/24      *[OSPF/150] 00:02:34, metric 0, tag 0
                    >  to 10.0.1.2 via ge-0/0/1.0
10.100.100.2/32    *[OSPF/150] 00:02:34, metric 0, tag 0
                    >  to 10.0.1.2 via ge-0/0/1.0
224.0.0.5/32       *[OSPF/10] 00:10:13, metric 1
                       MultiRecv

mgmt_junos.inet.0: 3 destinations, 3 routes (3 active, 0 holddown, 0 hidden)

inet6.0: 1 destinations, 1 routes (1 active, 0 holddown, 0 hidden)
```

As a result with static default route on `r1` towards `r2` and OSPF between `r2` and `r3` redistributing direct routes from `r2` to `r3` and aggregate routes from `r3` to `r2` we have a reachability between `r1` and loopbacks on `r3` (*that were aggregated*)

```
anton@r1> ping 172.20.0.1 
PING 172.20.0.1 (172.20.0.1): 56 data bytes
64 bytes from 172.20.0.1: icmp_seq=0 ttl=63 time=1.441 ms
64 bytes from 172.20.0.1: icmp_seq=1 ttl=63 time=1.257 ms
^C
--- 172.20.0.1 ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max/stddev = 1.257/1.349/1.441/0.092 ms
```

no-readvertise option
Excludes the static routes from being exported into any other dynamic protocol through the referenced export policy even though the route may meet the match criteria.

#### Generated routes

Are similar in nature and configuration to aggregate routes. Like aggregate routes, generated routes become active in the routing table when at least one contributing route (more specific route) for the generated route is also active in the routing table.

The main difference between an aggregate route and a generate routed is that a generated route receives the next hop of the primary contributing route. The primary contributing route is the route with lowest route preference that falls within the aggregated range of prefixes. If there are multiple routes that fall within the aggregated range that share the same route preference, the route with the lowest number prefix, not the lowest prefix length, is selected as the primary contributing route. For a route to qualify as a contributing route for a generated route, the route must have a valid forwarding next hop other than the local device; otherwise the generated route becomes hidden.