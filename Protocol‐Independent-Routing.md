
# Exam Objectives

- Static, aggregate, and generated routes
- Martian addresses
- Routing instances, including routing information base (RIB) (also known as routing table) group
- Load balancing
- Filter-based forwarding


## Static routes
**DEFAULT PREFERNECE 5**

Static routes are used in a networking environment for multiple purposes, including a default route for the autonomous system (AS) and as routes to customer or management networks. Unlike dynamic routing protocols, you manually configure the routing information provided by static routes on each router or multilayer switch in the network.

Starting state on `r1`

#CLI *Commands:
```
show interfaces descriptions
show interfaces terse | match "ge-0/0/[01].0|lo0.0"
show route table inet.0
```

```
anton@r1> show interfaces descriptions 
Interface       Admin Link Description
ge-0/0/0        up    up   Link from R1 to R2 - primary
ge-0/0/1        up    up   Link from R1 to R2 - secondary
```

```
anton@r1> show interfaces terse | match "ge-0/0/[01].0|lo0.0"    
ge-0/0/0.0              up    up   inet     10.0.0.1/30     
ge-0/0/1.0              up    up   inet     10.0.0.5/30     
lo0.0                   up    up   inet     10.255.255.1        --> 0/0


```

```
anton@r1> show route table inet.0 

inet.0: 5 destinations, 5 routes (5 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

10.0.0.0/30        *[Direct/0] 00:03:22
                    >  via ge-0/0/0.0
10.0.0.1/32        *[Local/0] 00:03:22
                       Local via ge-0/0/0.0
10.0.0.4/30        *[Direct/0] 00:03:22
                    >  via ge-0/0/1.0
10.0.0.5/32        *[Local/0] 00:03:22
                       Local via ge-0/0/1.0
10.255.255.1/32    *[Direct/0] 00:03:22
                    >  via lo0.0
```

### Basic Next-Hop

#### Scenario 1 - 'simple static routes'

All configuration for static routes occurs at the [edit routing-options] level of the hierarchy. A basic static route consists of a destination prefix and its associated next hop.


#CLI *Commands:
```
set routing-options static route 10.255.255.2/32 next-hop 10.0.0.2
show route 10.255.255.2 exact
show route table inet.0 10.255.255.2 detail
```

```
anton@r1# show | compare 
[edit]
+  routing-options {
+      static {
+          route 10.255.255.2/32 next-hop 10.0.0.2;
+      }
+  }

[edit]
```

```
anton@r1# run show route 10.255.255.2 exact 

inet.0: 6 destinations, 6 routes (6 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

10.255.255.2/32    *[Static/5] 00:00:29
                    >  to 10.0.0.2 via ge-0/0/0.0

anton@r1# run ping 10.255.255.2 
PING 10.255.255.2 (10.255.255.2): 56 data bytes
64 bytes from 10.255.255.2: icmp_seq=0 ttl=64 time=1.092 ms
64 bytes from 10.255.255.2: icmp_seq=1 ttl=64 time=1.048 ms
^C
--- 10.255.255.2 ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max/stddev = 1.048/1.070/1.092/0.022 ms
```



### Qualified Next-Hop
**DEFAULT PREFERNECE 5**

#### Scenario 2 - 'Qualified next-hop routes'

With qualified next-hop, you can specify multiple next-hops for the same destination, each with different properties such as preference, weight, or color. This allows for more granular control over how traffic is routed to a destination.

The default preference value of static routes is 5. This preference makes them more likely to be active than OSPF, IS-IS, or BGP for matching prefixes. Use this option to increase the value of the static routes to prefer other sources of routing information.


#CLI *Commands:
```
set routing-options static route 10.255.255.2/32 qualified-next-hop 10.0.0.6 preference 6
show route 10.255.255.2
show route 10.255.255.2 active-path
```

In the sample configuration shown, the 10.0.0.2 next hop assumes the default static route preference of 5, whereas the qualified 10.0.0.6 next hop uses the defined route preference of 6. All traffic using this static route uses the 10.0.0.2 next hop unless it becomes unavailable. 

```
anton@r1# run show route 10.255.255.2 exact 

inet.0: 6 destinations, 7 routes (6 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

10.255.255.2/32    *[Static/5] 00:06:51
                    >  to 10.0.0.2 via ge-0/0/0.0
                    [Static/6] 00:01:35
                    >  to 10.0.0.6 via ge-0/0/1.0

```

Static routes remain in the routing table until you remove them or until they become inactive. One possible scenario in which a static route becomes inactive is when the IP address used as the next hop becomes unreachable.

To test the qualified next-hop we can shutdown 'primary' interface on `r1`:
```
anton@r1# run show interfaces descriptions    
Interface       Admin Link Description
ge-0/0/0        down  down Link from R1 to R2 - primary
ge-0/0/1        up    up   Link from R1 to R2 - secondary

[edit]
anton@r1# run show route 10.255.255.2 

inet.0: 5 destinations, 5 routes (5 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

10.255.255.2/32    *[Static/6] 00:03:50
                    >  to 10.0.0.6 via ge-0/0/1.0
```

#### Static Route Default Options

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

For example lets set the default route preference at the defaults hierarchy and also at the route level.

#CLI *Commands:
```
set routing-options static defaults preference 14
show route protocol static 
```

```
anton@r1# edit routing-options static 

[edit routing-options static]
anton@r1# show 
defaults {
    preference 14;
}
route 10.255.255.2/32 {
    next-hop 10.0.0.2;
    qualified-next-hop 10.0.0.6 {
        preference 6;
    }
}

[edit routing-options static]
```

```
anton@r1# run show route protocol static 

inet.0: 6 destinations, 7 routes (6 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

10.255.255.2/32    *[Static/6] 00:07:44
                    >  to 10.0.0.6 via ge-0/0/1.0
                    [Static/14] 00:02:02
                    >  to 10.0.0.2 via ge-0/0/0.0
```

## Aggregate routes
**DEFAULT PREFERNECE 130**

Aggregate routes allow you to combine groups of routes with common addresses into a single entry. By combining routes into a single entry, you can decrease the number of route advertisements sent by your device, thus decreasing the size of the routing tables maintained by neighboring devices. A second advantage of advertising a single route prefix that represents all other internal route prefixes is that internal routing instabilities can be hidden from external peers.

You configure aggregate routes at the [edit routing-options] hierarchy level. An aggregate route consists of a destination summary prefix that represents more specific routes, also known as contributing routes. Aggregate routes become active in the routing table when at least one of the contributing routes for the aggregate is also active in the routing table.

By default, the software assigns aggregate routes a route preference of 130 and a next-hop value of reject. If the system advertising the aggregate route receives a packet destined to an IP address within the aggregate route but a more specific route does not exist, the software drops the packet and sends an ICMP message back to the source device. You can modify the default route preference and next-hop type.

#### Scenario 3 - 'aggregate routes'

We will split 172.20.0.0/24 into /29s and assign them to Lo0 on R3

*Configuration*

#CLI *Commands:
```
set interfaces lo0 unit 0 family inet address 172.20.0.1/29
set interfaces lo0 unit 0 family inet address 172.20.0.9/29
set interfaces lo0 unit 0 family inet address 172.20.0.17/29
set interfaces lo0 unit 0 family inet address 172.20.0.25/29
set interfaces lo0 unit 0 family inet address 172.20.0.33/29
set interfaces lo0 unit 0 family inet address 172.20.0.41/29
set interfaces lo0 unit 0 family inet address 172.20.0.249/29
set interfaces lo0 unit 0 family inet address 172.20.0.241/29
set interfaces lo0 unit 0 family inet address 172.20.0.233/29
```

```
anton@r3# run show route table inet.0 

inet.0: 21 destinations, 21 routes (21 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

10.0.0.8/30        *[Direct/0] 00:27:26
                    >  via ge-0/0/2.0
10.0.0.10/32       *[Local/0] 00:27:26
                       Local via ge-0/0/2.0
10.255.255.3/32    *[Direct/0] 00:27:26
                    >  via lo0.0
172.20.0.0/29      *[Direct/0] 00:00:08
                    >  via lo0.0
172.20.0.1/32      *[Local/0] 00:00:08
                       Local via lo0.0
172.20.0.8/29      *[Direct/0] 00:00:08
                    >  via lo0.0
172.20.0.9/32      *[Local/0] 00:00:08
                       Local via lo0.0
172.20.0.16/29     *[Direct/0] 00:00:08
                    >  via lo0.0
172.20.0.17/32     *[Local/0] 00:00:08
                       Local via lo0.0
172.20.0.24/29     *[Direct/0] 00:00:08
                    >  via lo0.0
172.20.0.25/32     *[Local/0] 00:00:08
                       Local via lo0.0
172.20.0.32/29     *[Direct/0] 00:00:08
                    >  via lo0.0
172.20.0.33/32     *[Local/0] 00:00:08
                       Local via lo0.0
172.20.0.40/29     *[Direct/0] 00:00:08
                    >  via lo0.0
172.20.0.41/32     *[Local/0] 00:00:08
                       Local via lo0.0
172.20.0.232/29    *[Direct/0] 00:00:08
                    >  via lo0.0
172.20.0.233/32    *[Local/0] 00:00:08
                       Local via lo0.0
172.20.0.240/29    *[Direct/0] 00:00:08
                    >  via lo0.0
172.20.0.241/32    *[Local/0] 00:00:08
                       Local via lo0.0
172.20.0.248/29    *[Direct/0] 00:00:08
                    >  via lo0.0
172.20.0.249/32    *[Local/0] 00:00:08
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

#CLI *Commands:
```
set routing-options aggregate route 172.20.0.0/27
set routing-options aggregate route 172.20.0.240/28
show route table inet.0 protocol aggregate detail
```


```
anton@r3# run show route table inet.0                

inet.0: 23 destinations, 23 routes (23 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

10.0.0.8/30        *[Direct/0] 00:32:24
                    >  via ge-0/0/2.0
10.0.0.10/32       *[Local/0] 00:32:24
                       Local via ge-0/0/2.0
10.255.255.3/32    *[Direct/0] 00:32:24
                    >  via lo0.0
172.20.0.0/27      *[Aggregate/130] 00:00:57
                       Reject
172.20.0.0/29      *[Direct/0] 00:05:06
                    >  via lo0.0
172.20.0.1/32      *[Local/0] 00:05:06
                       Local via lo0.0
172.20.0.8/29      *[Direct/0] 00:05:06
                    >  via lo0.0
172.20.0.9/32      *[Local/0] 00:05:06
                       Local via lo0.0
172.20.0.16/29     *[Direct/0] 00:05:06
                    >  via lo0.0
172.20.0.17/32     *[Local/0] 00:05:06
                       Local via lo0.0
172.20.0.24/29     *[Direct/0] 00:05:06
                    >  via lo0.0
172.20.0.25/32     *[Local/0] 00:05:06
                       Local via lo0.0
172.20.0.32/29     *[Direct/0] 00:05:06
                    >  via lo0.0
172.20.0.33/32     *[Local/0] 00:05:06
                       Local via lo0.0
172.20.0.40/29     *[Direct/0] 00:05:06
                    >  via lo0.0
172.20.0.41/32     *[Local/0] 00:05:06
                       Local via lo0.0
172.20.0.232/29    *[Direct/0] 00:05:06
                    >  via lo0.0
172.20.0.233/32    *[Local/0] 00:05:06
                       Local via lo0.0
172.20.0.240/28    *[Aggregate/130] 00:00:57
                       Reject
172.20.0.240/29    *[Direct/0] 00:05:06
                    >  via lo0.0
172.20.0.241/32    *[Local/0] 00:05:06
                       Local via lo0.0
172.20.0.248/29    *[Direct/0] 00:05:06
                    >  via lo0.0
172.20.0.249/32    *[Local/0] 00:05:06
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
                Age: 1:26 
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
                Age: 1:26 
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


#### Scenario 4 - 'aggregate route redistribution'

Although OSPF is not covered in this lab we will set up a quick OSPF between `r2` and `r3` and redistribute the aggregate to see the results

#CLI *Commands:
```
# r2
set policy-options policy-statement CONNECTED-TO-OSPF from protocol direct
set policy-options policy-statement CONNECTED-TO-OSPF then accept
set protocols ospf area 0.0.0.0 interface ge-0/0/2.0
set protocols ospf export CONNECTED-TO-OSPF

# r3
set policy-options policy-statement AGGREGATE-TO-OSPF from protocol aggregate
set policy-options policy-statement AGGREGATE-TO-OSPF then accept
set protocols ospf area 0.0.0.0 interface ge-0/0/2.0
set protocols ospf export AGGREGATE-TO-OSPF

# r1
set routing-options static route 0.0.0.0/0 next-hop 10.0.0.2 
set routing-options static route 0.0.0.0/0 next-hop 10.0.0.6 preference 15

# 
show ospf neighbor
show route protocol ospf 
```


```
anton@r2> show ospf neighbor 
Address          Interface              State           ID               Pri  Dead
10.0.0.10        ge-0/0/2.0             Full            10.255.255.3     128    31
```

`r2` knows about the aggregate networks on `r3`
```
anton@r2> show route protocol ospf 

inet.0: 10 destinations, 10 routes (10 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

172.20.0.0/27      *[OSPF/150] 00:02:04, metric 0, tag 0
                    >  to 10.0.0.10 via ge-0/0/2.0
172.20.0.240/28    *[OSPF/150] 00:02:04, metric 0, tag 0
                    >  to 10.0.0.10 via ge-0/0/2.0
224.0.0.5/32       *[OSPF/10] 00:04:52, metric 1
```

`r3` knows about `r1` to return the icmp reply

As a result with static default route on `r1` towards `r2` and OSPF between `r2` and `r3` redistributing direct routes from `r2` to `r3` and aggregate routes from `r3` to `r2` we have a reachability between `r1` and loopbacks on `r3` (*that were aggregated*)

```
anton@r1> show route 0.0.0.0/0 exact 

inet.0: 7 destinations, 8 routes (7 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

0.0.0.0/0          *[Static/15] 00:00:44
                    >  to 10.0.0.2 via ge-0/0/0.0
                       to 10.0.0.6 via ge-0/0/1.0
```

```
anton@r1> ping 172.20.0.241    
PING 172.20.0.241 (172.20.0.241): 56 data bytes
64 bytes from 172.20.0.241: icmp_seq=0 ttl=63 time=1.577 ms
64 bytes from 172.20.0.241: icmp_seq=1 ttl=63 time=5.507 ms
64 bytes from 172.20.0.241: icmp_seq=2 ttl=63 time=1.249 ms
64 bytes from 172.20.0.241: icmp_seq=3 ttl=63 time=1.326 ms
64 bytes from 172.20.0.241: icmp_seq=4 ttl=63 time=1.363 ms
^C
--- 172.20.0.241 ping statistics ---
5 packets transmitted, 5 packets received, 0% packet loss
round-trip min/avg/max/stddev = 1.249/2.204/5.507/1.655 ms
```

#### Scenario 5 - 'no-readvertise'

Excludes the static routes from being exported into any other dynamic protocol through the referenced export policy even though the route may meet the match criteria.

Currently `r2` does not know about `r1` Lo0 IP. Lets add a static route and then advertise it to `r3` via OSPF and then block it.

#CLI *Commands:
```
set routing-options static route 10.255.255.1/32 next-hop 10.0.0.1
edit policy-options policy-statement CONNECTED-TO-OSPF
	insert from protocol static after direct
set routing-options static route 10.255.255.1/32 next-hop 10.0.0.1 no-readvertise
```


`r3` can reach Lo0 of `r1` before we add no-advertise 
```
anton@r3> show route protocol ospf   

inet.0: 28 destinations, 28 routes (28 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

10.0.0.0/30        *[OSPF/150] 00:45:41, metric 0, tag 0
                    >  to 10.0.0.9 via ge-0/0/2.0
10.0.0.4/30        *[OSPF/150] 00:45:41, metric 0, tag 0
                    >  to 10.0.0.9 via ge-0/0/2.0
10.255.255.1/32    *[OSPF/150] 00:00:27, metric 0, tag 0
                    >  to 10.0.0.9 via ge-0/0/2.0
10.255.255.2/32    *[OSPF/150] 00:45:41, metric 0, tag 0
                    >  to 10.0.0.9 via ge-0/0/2.0
224.0.0.5/32       *[OSPF/10] 00:45:51, metric 1
                       MultiRecv
anton@r3> ping 10.255.255.1 
PING 10.255.255.1 (10.255.255.1): 56 data bytes
64 bytes from 10.255.255.1: icmp_seq=0 ttl=63 time=1.407 ms
^C
--- 10.255.255.1 ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max/stddev = 1.407/1.492/1.576/0.084 ms
```

Now the route has been withdrawn form being advertised via OSPF on`r2` although the export policy allows it.
```

anton@r3> show route protocol ospf    

inet.0: 27 destinations, 27 routes (27 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

10.0.0.0/30        *[OSPF/150] 00:47:49, metric 0, tag 0
                    >  to 10.0.0.9 via ge-0/0/2.0
10.0.0.4/30        *[OSPF/150] 00:47:49, metric 0, tag 0
                    >  to 10.0.0.9 via ge-0/0/2.0
10.255.255.2/32    *[OSPF/150] 00:47:49, metric 0, tag 0
                    >  to 10.0.0.9 via ge-0/0/2.0
224.0.0.5/32       *[OSPF/10] 00:47:59, metric 1
                       MultiRecv

```


## Generated routes
**Default preference 130**

Are similar in nature and configuration to aggregate routes. Like aggregate routes, generated routes become active in the routing table when at least one contributing route (more specific route) for the generated route is also active in the routing table.

The main difference between an aggregate route and a generate routed is that a generated route receives the next hop of the primary contributing route. The primary contributing route is the route with lowest route preference that falls within the aggregated range of prefixes. If there are multiple routes that fall within the aggregated range that share the same route preference, the route with the lowest number prefix, not the lowest prefix length, is selected as the primary contributing route. For a route to qualify as a contributing route for a generated route, the route must have a valid forwarding next hop other than the local device; otherwise the generated route becomes hidden.

#### Scenario 6 - 'simple generated routes'

#CLI *Commands:
```
set routing-options generate route 0.0.0.0/0 
show route protocol aggregate detail
```


```

anton@r3> show route table inet.0              

inet.0: 29 destinations, 29 routes (29 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

0.0.0.0/0          *[Aggregate/130] 00:00:17
                    >  to 10.0.0.9 via ge-0/0/2.0
10.0.0.0/30        *[OSPF/150] 01:03:33, metric 0, tag 0
                    >  to 10.0.0.9 via ge-0/0/2.0
10.0.0.4/30        *[OSPF/150] 01:03:33, metric 0, tag 0
                    >  to 10.0.0.9 via ge-0/0/2.0
10.0.0.8/30        *[Direct/0] 01:40:51
                    >  via ge-0/0/2.0
10.0.0.10/32       *[Local/0] 01:40:51
                       Local via ge-0/0/2.0
10.255.255.1/32    *[OSPF/150] 00:14:06, metric 0, tag 0
                    >  to 10.0.0.9 via ge-0/0/2.0
10.255.255.2/32    *[OSPF/150] 01:03:33, metric 0, tag 0
                    >  to 10.0.0.9 via ge-0/0/2.0
10.255.255.3/32    *[Direct/0] 01:40:51
                    >  via lo0.0
172.20.0.0/27      *[Aggregate/130] 01:09:24
                       Reject
172.20.0.0/29      *[Direct/0] 01:13:33
                    >  via lo0.0
172.20.0.1/32      *[Local/0] 01:13:33
                       Local via lo0.0
172.20.0.8/29      *[Direct/0] 01:13:33
                    >  via lo0.0
172.20.0.9/32      *[Local/0] 01:13:33
                       Local via lo0.0
172.20.0.16/29     *[Direct/0] 01:13:33
                    >  via lo0.0
172.20.0.17/32     *[Local/0] 01:13:33
                       Local via lo0.0
172.20.0.24/29     *[Direct/0] 01:13:33
                    >  via lo0.0
172.20.0.25/32     *[Local/0] 01:13:33
                       Local via lo0.0
172.20.0.32/29     *[Direct/0] 01:13:33
                    >  via lo0.0
172.20.0.33/32     *[Local/0] 01:13:33
                       Local via lo0.0
172.20.0.40/29     *[Direct/0] 01:13:33
                    >  via lo0.0
172.20.0.41/32     *[Local/0] 01:13:33
                       Local via lo0.0
172.20.0.232/29    *[Direct/0] 01:13:33
                    >  via lo0.0
172.20.0.233/32    *[Local/0] 01:13:33
                       Local via lo0.0
172.20.0.240/28    *[Aggregate/130] 01:09:24
                       Reject
172.20.0.240/29    *[Direct/0] 01:13:33
                    >  via lo0.0
172.20.0.241/32    *[Local/0] 01:13:33
                       Local via lo0.0
172.20.0.248/29    *[Direct/0] 01:13:33
                    >  via lo0.0
172.20.0.249/32    *[Local/0] 01:13:33
                       Local via lo0.0
224.0.0.5/32       *[OSPF/10] 01:03:43, metric 1
                       MultiRecv
```


```
anton@r3> show route protocol aggregate detail 

inet.0: 29 destinations, 29 routes (29 active, 0 holddown, 0 hidden)
0.0.0.0/0 (1 entry, 1 announced)
        *Aggregate Preference: 130
                Next hop type: Router, Next hop index: 601
                Address: 0x789a124
                Next-hop reference count: 10, key opaque handle: 0x0, non-key opaque handle: 0x0
                Next hop: 10.0.0.9 via ge-0/0/2.0, selected
                Session Id: 320
                State: <Active Int Ext>
                Age: 2:19 
                Validation State: unverified 
                Task: Aggregate
                Announcement bits (2): 0-KRT 2-OSPF 
                AS path: I 
                                Flags: Generate Depth: 1        Active
                Contributing Routes (4):
                        10.0.0.0/30 proto OSPF
                        10.0.0.4/30 proto OSPF
                        10.255.255.1/32 proto OSPF
                        10.255.255.2/32 proto OSPF
                Thread: junos-main 

172.20.0.0/27 (1 entry, 1 announced)
        *Aggregate Preference: 130
                Next hop type: Reject, Next hop index: 0
                Address: 0x78992b4
                Next-hop reference count: 4, key opaque handle: 0x0, non-key opaque handle: 0x0
                State: <Active Int Ext>
                Age: 1:11:26 
                Validation State: unverified 
                Task: Aggregate
                Announcement bits (2): 0-KRT 2-OSPF 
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
                Age: 1:11:26 
                Validation State: unverified 
                Task: Aggregate
                Announcement bits (2): 0-KRT 2-OSPF 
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
