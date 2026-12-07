1. 准备工作：
   1. 打开FW 输入
    - admin
    - Huawei@123
   2. 开多执行
    u t m
    sys
    us con 0
    id 0
    sc 0
    his m 30
    q
   退出多执行
## 2. fw配置
打开记事本 复制环回口和vlanif口内容，一会儿创建虚拟实例会清楚ip信息
vs en
dis cur 需要记录的三层口
- vlanif204 10.1.200.14
- vlanif205 10.1.200.18
- vlanif206 10.1.200.22
- vlanif207 10.1.200.26
- lo1 10.1.0.8
- lo2 10.1.0.9
启用虚拟系统
vs en

vs n Employee
 as int lo1
 as vl 204
 as vl 206
q

vs n Guest
 as int lo2
 as vl 205
 as vl 207
q
粘贴刚才的内容，可以通过dis ip in br查看刚才的三层口地址刷没刷上

配置Employee系统，包含virif1 10.1.200.253，206，204
sw vs Employee
sys

int Vi 1
 ip add 10.1.200.253 32
q

fir z trust
 ad int vl 206
q

fir z untrust
 ad int vl 204
 ad int vir 1
q

sec
 ru na ospf
  source-zone trust
  source-zone untrust
  source-zone local
  destination-zone trust
  destination-zone untrust
  destination-zone local
  service ospf
  ac p
 q
q

return
sys
通过dis his查看然后复制出来修改再刷Guest的,包含virif2 10.1.200.254 
sw vs Employee
sys

int Vi 2
 ip add 10.1.200.254 32
q

fir z trust
 ad int vl 207
q

fir z untrust
 ad int vl 205
 ad int vir 2
q

sec
 ru na ospf
  source-zone trust
  source-zone untrust
  source-zone local
  destination-zone trust
  destination-zone untrust
  destination-zone local
  service ospf
  ac p
 q
q

return
sys

然后配置防火墙ospf
ospf 1 rou 10.1.0.8 vpn Employee
 v s
 a 1
  ne 10.1.0.8 0.0.0.0
  ne 10.1.200.14 0.0.0.0
  ne 10.1.200.22 0.0.0.0
 q
q

ospf 2 rou 10.1.0.9 vpn Guest
 v s
 a 2
  ne 10.1.0.9 0.0.0.0
  ne 10.1.200.18 0.0.0.0
  ne 10.1.200.26 0.0.0.0
  ns
 q
q

## 3. ac配置
1. 创建vlanbatch
v b 51 to 55 100 to 105 203
di ll n b
int g0/0/1
p t a v 51 to 55 100 to 105 203
q
创建vlan pool
vl po employee
vl 51 to 55
q
vl po Guest
vl 101 to 105
q

2. 进入wlan视图开始配置wlan
需要查看t2 acc2连接到mac地址作为新ap的 mac
wlan
ap-i 1 ap-mac 00e0-fc66-08b0 这里可以额外确认一下id是不是有0了，有0了就从1开始配置
ap-name X_T2_AP1
ap-g X 这里可以在wlan视图dis th再确认一下分组
y
q

创建sec模板
sec na employee
sec wpa-wpa2 psk pass-phrase Huawei@123 aes
y
sec na guest
sec wpa-wpa2 psk pass-phrase Huawei@123 aes
y

配置vap模板vlan pool
vap na employee
service-vlan vlan-pool employee
y
vap na guest
service-vlan vlan-pool Guest 注意这里只有guest的vlan pool是大写的Guest、
y
q
q

3. 配置ospf
ospf 1 rou 10.1.0.11
a 0 
ne 10.1.0.11 0.0.0.0
ne 10.1.200.10 0.0.0.0
这里的ospf可以复制给T1和T2使用
q
q

## 3. export1配置
1. 先取消两个出口之间的二层链接
int g0/0/2 
undo port switch
2. 创建ospf配置
ospf 1 rou 10.1.0.1
default-r
a 0
 ne 10.1.0.1 0.0.0.0
 ne 10.1.200.1 0.0.0.0
q
q
3. 创建出口的acl 只能放行11-15 21-25 51-55 101-105的网段
acl 2000
undo ru 5
这里先在记事本批量复制五个然后再五个一组复制三个，然后开始替换
ru p sou 10.1.11.0 0.0.0.255
ru p sou 10.1.12.0 0.0.0.255
ru p sou 10.1.13.0 0.0.0.255
ru p sou 10.1.14.0 0.0.0.255
ru p sou 10.1.15.0 0.0.0.255
ru p sou 10.1.21.0 0.0.0.255
ru p sou 10.1.22.0 0.0.0.255
ru p sou 10.1.23.0 0.0.0.255
ru p sou 10.1.24.0 0.0.0.255
ru p sou 10.1.25.0 0.0.0.255
ru p sou 10.1.51.0 0.0.0.255
ru p sou 10.1.52.0 0.0.0.255
ru p sou 10.1.53.0 0.0.0.255
ru p sou 10.1.54.0 0.0.0.255
ru p sou 10.1.55.0 0.0.0.255
ru p sou 10.1.101.0 0.0.0.255
ru p sou 10.1.102.0 0.0.0.255
ru p sou 10.1.103.0 0.0.0.255
ru p sou 10.1.104.0 0.0.0.255
ru p sou 10.1.105.0 0.0.0.255
ru p sou 172.22.8.72 0.0.0.0
q
di th 这里查看静态路由复制到出口2

#
ip route-static 0.0.0.0 0.0.0.0 10.255.1.254
ip route-static 0.0.0.0 0.0.0.0 10.255.2.254

## 4. export2配置
1. 先取消两个出口之间的二层链接
int g0/0/2 
undo port switch
2. 创建ospf配置
ospf 1 rou 10.1.0.2
default-r
a 0
 ne 10.1.0.2 0.0.0.0
 ne 10.1.200.5 0.0.0.0
q
q
3. 创建vlan，配置lo vlanif接口,配置下联二层口6/0/1
v b 202
int lo 0
 i a 10.1.0.2 32
q
int vl 202
 i a 10.1.200.5 30
q
int g6/0/1
 p l a
 p d v 202
q
4. 配置acl
复制和出口一同样的acl
acl 2000
ru p sou 10.1.11.0 0.0.0.255
ru p sou 10.1.12.0 0.0.0.255
ru p sou 10.1.13.0 0.0.0.255
ru p sou 10.1.14.0 0.0.0.255
ru p sou 10.1.15.0 0.0.0.255
ru p sou 10.1.21.0 0.0.0.255
ru p sou 10.1.22.0 0.0.0.255
ru p sou 10.1.23.0 0.0.0.255
ru p sou 10.1.24.0 0.0.0.255
ru p sou 10.1.25.0 0.0.0.255
ru p sou 10.1.51.0 0.0.0.255
ru p sou 10.1.52.0 0.0.0.255
ru p sou 10.1.53.0 0.0.0.255
ru p sou 10.1.54.0 0.0.0.255
ru p sou 10.1.55.0 0.0.0.255
ru p sou 10.1.101.0 0.0.0.255
ru p sou 10.1.102.0 0.0.0.255
ru p sou 10.1.103.0 0.0.0.255
ru p sou 10.1.104.0 0.0.0.255
ru p sou 10.1.105.0 0.0.0.255
ru p sou 172.22.8.72 0.0.0.0
q

复制e1的ospf配置然后进行配置
ospf 1 rou 10.1.0.2


这里还需要一个匹配到服务器10.1.60.101 0的规则
acl 3001
ru p ip sou 10.1.60.101 0
q
1. 配置nat地址池，配置两个出口的地址和nat转换规则
na ad 1 10.255.4.2 10.255.4.100
int g0/0/0
i a 10.255.3.1 24
na ou 2000
int g0/0/1
i a 10.255.4.1 24
na ou 2000 ad 1
na ser p t g c 8081 i 10.1.60.101 80
q
1. 添加刚才复制出来的两条到外部网关的静态路由
ip rou 0.0.0.0 0 10.255.3.254
ip rou 0.0.0.0 0 10.255.4.254
1. 创建traffic匹配规则
t c web operator or
i a 3001
q
t b web
red ip 10.255.4.254
q
t p web
c web b web
q
int vl 202
t web i
q
## 5. core配置
1. 首先创建vlan batch 对二层链路放行的内容进行配置，开启dhcp
vlan batch 51 to 55 100 to 105 201 to 209 60

interface GigabitEthernet0/0/3
 port trunk allow-pass vlan 51 to 55 100 to 105 203
quit

interface GigabitEthernet0/0/4
 undo port trunk allow-pass vlan 1
quit

interface GigabitEthernet0/0/5
 undo port trunk allow-pass vlan 1
quit

interface Eth-Trunk2
 port trunk allow-pass vlan 100 209
quit

dhcp enable
2. 创建vpn实例,并配置各个vlanif环回接口的vpn实例，无线业务的网关还需要额外配置地址
ip vpn Employee
rou 65001:1
ip vpn Guest
rou 65001:2
q

di cu 复制这里的地址，然后加上vpn实例后再重新刷回去
涉及的vlan 包括206-209 60 51-55 101-105 lo1 lo2，60无线业务的需要自己配置其中208 209，51-55，101-105是业务dhcp网关需要添加dhcp select global
#
interface Vlanif60
 ip binding vpn-instance Employee
 ip address 10.1.60.254 24
quit
#
interface Vlanif206
 i b v Employee
 ip address 10.1.200.21 255.255.255.252
#
interface Vlanif207
 i b v Guest
 ip address 10.1.200.25 255.255.255.252
#
interface Vlanif208
 i b v Employee
 ip address 10.1.200.29 255.255.255.252
 dhcp select global
#
interface Vlanif209
 i b v Employee
 ip address 10.1.200.33 255.255.255.252
 dh se gl
#
interface LoopBack1
 i b v Employee
 ip address 10.1.0.4 255.255.255.255
#
interface LoopBack2
 i b v Guest
 ip address 10.1.0.5 255.255.255.255
#
interface Vlanif51
 i b v Employee
 ip address 10.1.51.254 24
 dhcp select global
#
interface Vlanif52
 i b v Employee
 ip address 10.1.52.254 24
 dhcp select global
#
interface Vlanif53
 i b v Employee
 ip address 10.1.53.254 24
 dhcp select global
#
interface Vlanif54
 i b v Employee
 ip address 10.1.54.254 24
 dhcp select global
#
interface Vlanif55
 i b v Employee
 ip address 10.1.55.254 24
 dhcp select global
#
interface Vlanif101
 i b v Guest
 ip address 10.1.101.254 24
 dhcp select global
#
interface Vlanif102
 i b v Guest
 ip address 10.1.102.254 24
 dhcp select global
#
interface Vlanif103
 i b v Guest
 ip address 10.1.103.254 24
 dhcp select global
#
interface Vlanif104
 i b v Guest
 ip address 10.1.104.254 24
 dhcp select global
#
interface Vlanif105
 i b v Guest
 ip address 10.1.105.254 24
 dhcp select global
#

3. 修改30个dhcp地址池所属实例
用命令搜索所有地址池dis cu | in ip po
display current-configuration | include ip pool
ip pool employee51
 vpn-instance Employee
ip pool employee52
 vpn-instance Employee
ip pool employee53
 vpn-instance Employee
ip pool employee54
 vpn-instance Employee
ip pool employee55
 vpn-instance Employee
ip pool finance31
 vpn-instance Employee
ip pool finance32
 vpn-instance Employee
ip pool finance33
 vpn-instance Employee
ip pool finance34
 vpn-instance Employee
ip pool finance35
 vpn-instance Employee
ip pool guest101
 vpn-instance Guest
ip pool guest102
 vpn-instance Guest
ip pool guest103
 vpn-instance Guest
ip pool guest104
 vpn-instance Guest
ip pool guest105
 vpn-instance Guest
ip pool hr41
 vpn-instance Employee
ip pool hr42
 vpn-instance Employee
ip pool hr43
 vpn-instance Employee
ip pool hr44
 vpn-instance Employee
ip pool hr45
 vpn-instance Employee
ip pool market11
 vpn-instance Employee
ip pool market12
 vpn-instance Employee
ip pool market13
 vpn-instance Employee
ip pool market14
 vpn-instance Employee
ip pool market15
 vpn-instance Employee
ip pool purchase21
 vpn-instance Employee
ip pool purchase22
 vpn-instance Employee
ip pool purchase23
 vpn-instance Employee
ip pool purchase24
 vpn-instance Employee
ip pool purchase25
 vpn-instance Employee
4. 创建ospf的两个示例的过滤路由列表
Employee的
ip ip-p E d 10.1.11.0 24 
批量复制，到55网段
Guest的
ip ip-p G d 10.1.101.0 24 
批量复制，到105网段
最后统一加两个放行
ip ip-p E p 0.0.0.0 0 le 32
ip ip-p G p 0.0.0.0 0 le 32
5. 配置两个acl
- acl 3000 这条acl是匹配员工无线到服务器的流量，作用就是由于员工无线的网关就在core的employee实例中，直接就有到服务器的路由，直接走内网路径就过去了，后续用重定向把这部分路由强行送到fw的204网关，相当于世道fw的employee的untrust区域，过一遍防火墙，就是再从防火墙204查表，从防火墙206那出来，再回到employee206这再去服务器
ru p ip sou 10.1.51.0 0.0.0.255 de 10.1.60.0 0.0.0.255
ru p ip sou 10.1.52.0 0.0.0.255 de 10.1.60.0 0.0.0.255
ru p ip sou 10.1.53.0 0.0.0.255 de 10.1.60.0 0.0.0.255
ru p ip sou 10.1.54.0 0.0.0.255 de 10.1.60.0 0.0.0.255
ru p ip sou 10.1.55.0 0.0.0.255 de 10.1.60.0 0.0.0.255
q
acl 3001 这个配置在core 204的口上很巧妙，相当于就是外网的访问路径了，要不不会是从204那过来，然后重定向到出口二的地址，让他从t2到处去，在t2那配置了第二段就是直走4.1那个口
ru p ip sou 10.1.60.101 0
q

具体的绑定重定向语句
int vl 204
traffic-red i a 3001 ip 10.1.200.5
q
int g0/0/3
traffic-red i a 3000 vpn Employee ip 10.1.200.22
q

6. 配置ospf
public的进程
ospf 1 rou 10.1.0.3
a 0
ne 10.1.0.3 0.0.0.0
ne 10.1.200.2 0.0.0.0
ne 10.1.200.6 0.0.0.0
ne 10.1.200.9 0.0.0.0
q
a 1
ne 10.1.200.13 0.0.0.0
fil ip G im
q
a 2
ne 10.1.200.17 0.0.0.0
fil ip E im
ns
q
q

employee的进程
ospf 2 rou 10.1.0.4 vpn Employee
v s
si vl 51
si vl 52
si vl 53
si vl 54
si vl 55
si vl 60
a 1
ne 10.1.0.0 0.0.255.255
q
q


guest的进程
ospf 3 rou 10.1.0.5 vpn Guest
v s
si vl 101
si vl 102
si vl 103
si vl 104
si vl 105
a 2
ne 10.1.0.0 0.0.255.255
ns
q
q

## 6. T1_AGG1配置
1. 配置vlan batch，在两个eth链路进行放行
v b 11 to 15 21 to 25 100 208
int eth 1
p t a v 100 208
q
int eth 2
p l h
p h t v 11 to 15 21 to 25 100
q
int eth 3
p l h
p h t v 11 to 15 21 to 25
q
dh en



2. 配置11-15 21-25业务网关
int vl 11
i a  10.1.11.254 24
dh se re
dh re ser 10.1.200.29
配置完一个批量复制完所有的
int vl 11
i a  10.1.11.254 24
dh se re
dh re ser 10.1.200.29
int vl 12
i a  10.1.12.254 24
dh se re
dh re ser 10.1.200.29
int vl 13
i a  10.1.13.254 24
dh se re
dh re ser 10.1.200.29
int vl 14
i a  10.1.14.254 24
dh se re
dh re ser 10.1.200.29
int vl 15
i a  10.1.15.254 24
dh se re
dh re ser 10.1.200.29

int vl 21
i a  10.1.21.254 24
dh se re
dh re ser 10.1.200.29
int vl 22
i a  10.1.22.254 24
dh se re
dh re ser 10.1.200.29
int vl 23
i a  10.1.23.254 24
dh se re
dh re ser 10.1.200.29
int vl 24
i a  10.1.24.254 24
dh se re
dh re ser 10.1.200.29
int vl 25
i a  10.1.25.254 24
dh se re
dh re ser 10.1.200.29
3. 配置ospf
ospf 1 rou 10.1.0.6
静默所有业务网关
si vl 11 批量复制
a 1
ne 10.1.0.0 0.0.255.255
q
q

4. 创建vlan pool
vl po market
vl 11 to 15
vl po procure
vl 21 to 25
q


## 7. T2_AGG1配置
1. 配置vlan batch，在两个eth链路进行放行
v b 31 to 35 41 to 45 100 209
int eth 1
p t a v 100 209
q
int eth 2
p l h
p h t v 31 to 35 41 to 45
q
int eth 3
p l h
p h t v 31 to 35 41 to 45 100
q
dh en
2. 配置31-35 41-45业务网关
int vl 31
i a  10.1.31.254 24
dh se re
dh re ser 10.1.200.33
配置完一个批量复制完所有的
int vl 41
i a  10.1.41.254 24
dh se re
dh re ser 10.1.200.33
int vl 42
i a  10.1.42.254 24
dh se re
dh re ser 10.1.200.33
int vl 43
i a  10.1.43.254 24
dh se re
dh re ser 10.1.200.33
int vl 44
i a  10.1.44.254 24
dh se re
dh re ser 10.1.200.33
int vl 45
i a  10.1.45.254 24
dh se re
dh re ser 10.1.200.33

int vl 31
i a  10.1.31.254 24
dh se re
dh re ser 10.1.200.33
int vl 32
i a  10.1.32.254 24
dh se re
dh re ser 10.1.200.33
int vl 33
i a  10.1.33.254 24
dh se re
dh re ser 10.1.200.33
int vl 34
i a  10.1.34.254 24
dh se re
dh re ser 10.1.200.33
int vl 35
i a  10.1.35.254 24
dh se re
dh re ser 10.1.200.33
3. 配置ospf
ospf 1 rou 10.1.0.7
静默所有业务网关
si vl 31 批量复制
a 1
ne 10.1.0.0 0.0.255.255
q
q

4. 创建vlan pool
vl po finance
vl 31 to 35
vl po hr
vl 41 to 45
q

## 7. acc2配置
v b 100
int eth 1
p l t
p t a v 100
int g0/0/22
p l a 
p d v 100

