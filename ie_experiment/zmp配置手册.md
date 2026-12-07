sszcb-Z
# isis配置
1. 在全局配置PE的isis，在全局视图开启bfd，在isis视图中，设置bfd开启全接口，设置bfd最小发送和接收间隔，配置网络实体号和域认证。
router id 1.0.0.1
bfd
isis 1
 is-level level-2
 cost-style wide
 bfd all-interfaces enable
 bfd all-interfaces min-tx-interval 15 min-rx-interval 15
 network-entity 49.0001.0010.0000.0001.00
 domain-authentication-mode md5 cipher Huawei@123
 frr
  loop-free-alternate level-2
2. 在三个接口上开启isis，对其进行配置，配置接口类型，接口认证和2way及cost int g0/0/3
   isis enable
 isis circuit-type p2p
 isis authentication-mode md5 Huawei@123
 isis ppp-negotiation 2-way
 isis cost 4

int g0/0/1
 isis enable
 isis circuit-type p2p
 isis authentication-mode md5 Huawei@123
 isis ppp-negotiation 2-way

int g0/0/2
 isis enable
 isis circuit-type p2p
 isis authentication-mode md5 Huawei@123
 isis ppp-negotiation 2-way
3. Lo0加入isis int lo0 isis enable
4. 修改routerid和 networkentity复制到其他pe上
检查语句 dis isis pe
Dis bfd session all
Dis isis frr summary

# mpls配置
在全局中配置bfd监测mpls会话，在mpls视图中开启bfd，设置bfd触发条件，设置bfd最小接收时间s开启ldp
bfd
 mpls-passive
mpls lsr-id 1.0.0.1
mpls
 mpls bfd enable
 mpls bfd-trigger host
 mpls bfd min-rx 15 min-tx 15

mpls ldp

在接口中配置mpls和ldp
interface GigabitEthernet 0/0/0
 mpls
 mpls ldp
 isis ldp-sync

interface GigabitEthernet 0/0/1
 mpls
 mpls ldp
 isis ldp-sync

interface GigabitEthernet 0/0/2
 mpls
 mpls ldp
 isis ldp-sync

阶段检查：
display mpls ldp interface
display mpls ldp peer
display mpls ldp session
ping lsp ip 5.0.0.5 32

## 开始配置pe之间的bgp
Ce-pe之间建立的是普通的ipv4ebgp邻居，pe之间建立的是带有vpnv4的ibgp邻居（），pe和ce之间是通过bgp进程绑定哪个vpn实例然后去查哪个实例的表去和目标建邻居，进入哪个实例的路由表是根据这个建邻居的pe接口决定的，逻辑是这样，首先是根据邻居的地址去查路由表，如果有实例就是去查对应的实例的路由表，所以显然如果有这个路由项，在pe本机上的出接口也就是建立邻居的这个口肯定是属于bgp绑定的这个实例的，然后根据ip路由和这个目标建立邻居，至于对端ce则是根据他的bgp绑定的哪个实例决定的，具体过程和pe是相同的，所以他可能绑的是别的实例但这并不影响，只要这个实例的路由表有到这个pe邻居的路由就可以，然后会把宣告进去的属于这个实例的路由发送到pe那边接口绑定的实例路由。这部分都和rt这些mpbgp的vpn4毫无关系

A.先从X_PE1开始，设置routerid取消ipv4单播地址组，把反射的这三个加到组里去配置
bgp 65000
 router-id 1.0.0.1
 undo default ipv4-unicast
 group rr internal
 peer 2.0.0.2 group rr
 peer 3.0.0.3 group rr
 peer 5.0.0.5 group rr
 peer rr connect-interface LoopBack0
 peer rr password cipher Huawei@123
 peer rr bfd enable
 peer rr bfd min-rx-interval 15 min-tx-interval 15
 ipv4-family vpnv4
  undo policy vpn-target
  reflector cluster-id 1.0.0.1
  peer 3.0.0.3 group rr
  peer 5.0.0.5 group rr
  peer 2.0.0.2 enable
  peer rr enable
  peer rr reflect-client

B.把上面的配置修改一下peer和routerid配置到X_PE2
bgp 65000
 router-id 2.0.0.2
 undo default ipv4-unicast
 group rr internal
 peer 1.0.0.1 group rr
 peer 4.0.0.4 group rr
 peer 6.0.0.6 group rr
 peer rr connect-interface LoopBack0
 peer rr password cipher Huawei@123
 peer rr bfd enable
 peer rr bfd min-rx-interval 15 min-tx-interval 15
 ipv4-family vpnv4
  undo policy vpn-target
  reflector cluster-id 1.0.0.1
  peer 4.0.0.4 group rr
  peer 6.0.0.6 group rr
  peer 1.0.0.1 enable
  peer rr enable
  peer rr reflect-client

C. 配置ype和zpe，这两个只建立和RR的bgp关系
bgp 65000
 router-id 3.0.0.3
 undo default ipv4-unicast
 peer 1.0.0.1 as-number 65000
 peer 1.0.0.1 connect-interface LoopBack 0
 peer 1.0.0.1 password cipher Huawei@123
 peer 1.0.0.1 bfd enable
 peer 1.0.0.1 bfd min-rx-interval 15 min-tx-interval 15
 ipv4-family vpnv4
  peer 1.0.0.1 enable

然后配置4.0.0.4,5.0.0.5,6.0.0.6,3,5是和1建，4,6是和2建
bgp 65000
 router-id 5.0.0.5
 undo default ipv4-unicast
 peer 1.0.0.1 as-number 65000
 peer 1.0.0.1 connect-interface LoopBack 0
 peer 1.0.0.1 password cipher Huawei@123
 peer 1.0.0.1 bfd enable
 peer 1.0.0.1 bfd min-rx-interval 15 min-tx-interval 15
 ipv4-family vpnv4
  peer 1.0.0.1 enable

bgp 65000
 router-id 4.0.0.4
 undo default ipv4-unicast
 peer 2.0.0.2 as-number 65000
 peer 2.0.0.2 connect-interface LoopBack 0
 peer 2.0.0.2 password cipher Huawei@123
 peer 2.0.0.2 bfd enable
 peer 2.0.0.2 bfd min-rx-interval 15 min-tx-interval 15
 ipv4-family vpnv4
  peer 2.0.0.2 enable

bgp 65000
 router-id 6.0.0.6
 undo default ipv4-unicast
 peer 2.0.0.2 as-number 65000
 peer 2.0.0.2 connect-interface LoopBack 0
 peer 2.0.0.2 password cipher Huawei@123
 peer 2.0.0.2 bfd enable
 peer 2.0.0.2 bfd min-rx-interval 15 min-tx-interval 15
 ipv4-family vpnv4
  peer 2.0.0.2 enable


## 开始pe们的配置，
PE的路由实例rd，rt，rd是本地有效的，会对应分配一个标签，收到的时候会根据这个标签去查本机的对应vpn实例路由
Vpnv4路由结构（这个存在于bgp的这个vpnv4路由表中，用于bgp的vpnv4的邻居传递的，并不一定加载到本机的全局ip实例路由表，这也就是为啥x园区作为RR可以传递R&D的原因）
结构大概就是 RD：IP RT（这个加的是出的，因为是传递出去的信息，然后到对端根据入的决定是否导入） next_hop VPN label(这个是第一个宣告发送这个vpnv4路由的pe分配的vpn标签，虽然本地唯一，但是因为nexthop就是他自己，报文都是到了这个pe这里才被解析，所以分配的这个本机有效的标签就可以在这里被正确解析进而找到正确的vpn实例路由表)
题目要求 X 园区与 Y 园区、门店之间的 OA 流量必须绕行 Z 数据中心，因此不能采用所有 VPN 实例相互直接导入路由的普通全互联方式，这里使用hub-spoke组网的方式进行组网，具体的就是只让x和y导出OA的路由，这样相当于X就不可能有nexthop为Y的Y的vpnv4（这里就是OA）路由，然后在z_pe上分别建立两个实例，OA_in和OA_out，一个用来导入x和y的vpnv4路由一个用来导出他们的vpnv4路由。
具体配置如下：
Xpe1
ip vpn-instance OA
 route-distinguisher 65000:1
 vpn-target 1:1 export-extcommunity
 vpn-target 2:2 import-extcommunity
Xpe2
ip vpn-instance OA
 route-distinguisher 65000:2
 vpn-target 1:1 export-extcommunity
 vpn-target 2:2 import-extcommunity
ype1
ip vpn-instance OA
 route-distinguisher 65000:3
 vpn-target 1:1 export-extcommunity
 vpn-target 2:2 import-extcommunity
ype1
ip vpn-instance R&D
 route-distinguisher 65000:4
 vpn-target 3:3 export-extcommunity
 vpn-target 4:4 import-extcommunity
ype1
ip vpn-instance OA
 route-distinguisher 65000:5
 vpn-target 1:1 export-extcommunity
 vpn-target 2:2 import-extcommunity
ype1
ip vpn-instance R&D
 route-distinguisher 65000:6
 vpn-target 3:3 export-extcommunity
 vpn-target 4:4 import-extcommunity
zpe1
ip vpn-instance OA_in
 route-distinguisher 65000:7
 vpn-target 1:1 import-extcommunity
zpe1
ip vpn-instance OA_out
 route-distinguisher 65000:8
vpn-target 2:2 export-extcommunity
zpe1
ip vpn-instance R&D
 route-distinguisher 65000:9
 vpn-target 4:4 export-extcommunity
 vpn-target 3:3 import-extcommunity
zpe2
ip vpn-instance OA_in
 route-distinguisher 65000:10
 vpn-target 1:1 import-extcommunity
zpe2
ip vpn-instance OA_out
 route-distinguisher 65000:11
vpn-target 2:2 export-extcommunity
zpe2
ip vpn-instance R&D
 route-distinguisher 65000:12
 vpn-target 4:4 export-extcommunity
 vpn-target 3:3 import-extcommunity

## 开始CE们配置，就是xyz的出口
X：因为x只有一个OA实例所以不用建实例了，直接都写进public就行了
X_Export1：
interface g0/0/7
 undo portswitch
 ip add 10.20.1.1 30

interface g0/0/8
 undo portswitch
 ip add 10.20.1.5 30
X_Export2：
interface g0/0/7
 undo portswitch
 ip add 10.20.1.9 30

interface g0/0/8
 undo portswitch
 ip add 10.20.1.6 30

Y：因为y有OA和R&D的vpn实例，所以建俩，名字无所谓，yce已经建立好了vpn实例即vpn2和vpn3直接使用就可以。
interface g0/0/7
 undo portswitch

interface g0/0/7.10
 ip binding vpn-instance vpn2
 dot1q termination vid 10
 arp broadcast enable
 ip add 10.20.2.1 30

interface g0/0/7.20
 ip binding vpn-instance vpn3
 dot1q termination vid 20
 arp broadcast enable
 ip add 10.20.2.5 30

interface g0/0/6
 undo portswitch

interface g0/0/6.10
 ip binding vpn-instance vpn2
 dot1q termination vid 10
 arp broadcast enable
 ip add 10.20.2.9 30

interface g0/0/6.20
 ip binding vpn-instance vpn3
 dot1q termination vid 20
 arp broadcast enable
 ip add 10.20.2.13 30

Z ：数据中心的设计比 Y 园区更复杂，因为除了 OA 和 R&D 隔离，还必须实现 OA 业务经中心绕行。本身没有预配，所以这里先配置好两个vpn实例：
ip vpn-instance OA
 route-distinguisher 65004:1

ip vpn-instance RD
 route-distinguisher 65004:2

配置与zpe1连接的ce对应接口
这里子接口10对面是oa_in，子接口20对面是oa_out
interface g0/0/7
 undo portswitch

interface g0/0/7.10
 ip binding vpn-instance OA 
 dot1q termination vid 10
 arp broadcast enable
 ip add 10.20.3.1 30

interface g0/0/7.11
 ip binding vpn-instance OA
 dot1q termination vid 11
 arp broadcast enable
 ip add 10.20.3.5 30

interface g0/0/7.20
 ip binding vpn-instance RD
 dot1q termination vid 20
 arp broadcast enable
 ip add 10.20.3.9 30

配置与zpe2连接的ce对应接口
interface g0/0/6
 undo portswitch

interface g0/0/6.10
 ip binding vpn-instance OA
 dot1q termination vid 10
 arp broadcast enable
 ip add 10.20.3.13 30

interface g0/0/6.11
 ip binding vpn-instance OA
 dot1q termination vid 11
 arp broadcast enable
 ip add 10.20.3.17 30

interface g0/0/6.20
 ip binding vpn-instance RD
 dot1q termination vid 20
 arp broadcast enable
 ip add 10.20.3.21 30


在Z_export1上创建业务网段
interface LoopBack 0
 ip binding vpn-instance OA
 ip add 10.3.101.254 24

interface LoopBack 1
 ip binding vpn-instance RD
 ip add 10.3.99.254 24

interface LoopBack 2
 ip binding vpn-instance RD
 ip add 10.3.100.254 24

## 配置CE和PE的eBGP邻居
X_PE1：
bgp 65000
 ipv4-family vpn-instance OA
  peer 10.20.1.1 as-number 65001
X_Export1：
bgp 65001
 router-id 10.1.0.1
 peer 10.20.1.2 as-number 65000
同样的
# X_PE2
bgp 65000
 ipv4-family vpn-instance OA
  peer 10.20.1.9 as-number 65001

# X_Export2
bgp 65001
 router-id 10.1.0.2
 peer 10.20.1.10 as-number 65000

# Y_PE1
bgp 65000
 ipv4-family vpn-instance OA
  peer 10.20.2.1 as-number 65003
 ipv4-family vpn-instance R&D
  peer 10.20.2.5 as-number 65003

# Y_PE2
bgp 65000
 ipv4-family vpn-instance OA
  peer 10.20.2.9 as-number 65003
 ipv4-family vpn-instance R&D
  peer 10.20.2.13 as-number 65003

# Y_Export1：
bgp 65003
 ipv4-family vpn-instance vpn2
  peer 10.20.2.2 as-number 65000
  peer 10.20.2.10 as-number 65000
 ipv4-family vpn-instance vpn3
  peer 10.20.2.6 as-number 65000
  peer 10.20.2.14 as-number 65000

# Z_PE1：
bgp 65000
 ipv4-family vpn-instance OA_In
  peer 10.20.3.1 as-number 65004
 ipv4-family vpn-instance OA_Out
  peer 10.20.3.5 as-number 65004
  peer 10.20.3.5 allow-as-loop 2
 ipv4-family vpn-instance R&D
  peer 10.20.3.9 as-number 65004

# Z_PE2：
bgp 65000
 ipv4-family vpn-instance OA_In
  peer 10.20.3.13 as-number 65004
 ipv4-family vpn-instance OA_Out
  peer 10.20.3.17 as-number 65004
  peer 10.20.3.17 allow-as-loop 2
 ipv4-family vpn-instance R&D
  peer 10.20.3.21 as-number 65004

# Z_Export1:
bgp 65004
 router-id 10.3.0.1
 ipv4-family vpn-instance OA
  peer 10.20.3.2 as-number 65000
  peer 10.20.3.6 as-number 65000
  peer 10.20.3.18 as-number 65000
  peer 10.20.3.14 as-number 65000
  network 10.3.101.0 24
 ipv4-family vpn-instance RD
  peer 10.20.3.10 as-number 65000
  peer 10.20.3.22 as-number 65000
  network 10.3.99.0 24
  network 10.3.100.0 24


# 开始配置x园区ospf和bpg的路由引入
#X e1
在原始的ospf1中把e1到pe的出口宣告进去
ospf 1
 area 0
  network 10.20.1.5 0.0.0.0

#X e2
在原始的ospf1中把e1到pe的出口宣告进去
ospf 1
 area 0
  network 10.20.1.6 0.0.0.0


修改路由优先级，让ebgp的比ospf外部引入的优先级高，防止从ebgp学到的路由不如ospf引入的优先级高，即e1可能会使用e2引入的外部ospf算出的路由

bgp 65001
 preference 120 255 255 
分别是ebgp ibgp 本地始发

# 将bgp路由引入ospf
使用type 1 相当于不只比较外部路由cost还会计算到asbr的cost，然后引入的时候还会加上tag
ospf 1
 default cost inherit-metric type 1
 import-route bgp type 1 tag 100

## 将ospf的路由引入到bgp中
配置guest的过滤前缀
ip ip-p G permit 10.1.101.0 24
ip ip-p G permit 10.1.102.0 24
ip ip-p G permit 10.1.103.0 24
ip ip-p G permit 10.1.104.0 24
ip ip-p G permit 10.1.105.0 24

配置ospf路由到bgp到过滤策略
route-policy o2b deny node 10
If-match tag 10
Route-policy o2b deny node 20
If-match ip-prefix Guest
Route policy o2b permit node 30

实际引入
bgp 65001
 import-route ospf 1 route-policy o2b







