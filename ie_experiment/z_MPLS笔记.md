5.4 六台 PE 的完整 RD、RT 规划
原脚本的 12 个实例配置汇总如下。每一行对应一个 VPN 实例的 RD 及导入导出命令。
设备	VPN 实例	RD	Export RT	Import RT
X_PE1	OA	65000:1	1:1	2:2
X_PE2	OA	65000:2	1:1	2:2
Y_PE1	OA	65000:3	1:1	2:2
Y_PE1	R&D	65000:4	3:3	4:4
Y_PE2	OA	65000:5	1:1	2:2
Y_PE2	R&D	65000:6	3:3	4:4
Z_PE1	OA_In	65000:7	—	1:1
Z_PE1	OA_Out	65000:8	2:2	—
Z_PE1	R&D	65000:9	4:4	3:3
Z_PE2	OA_In	65000:10	—	1:1
Z_PE2	OA_Out	65000:11	2:2	—
Z_PE2	R&D	65000:12	4:4	3:3

## 配置PE isis mpls ldp bfd
r i 1.0.0.1
bfd
mpls-p
m l 1.0.0.1
mp 
m b e
m b h
m b min-r 15 min 15
mp ld
is 1
i level-2
co wide
ne 49.0001.0010.0000.0001.00
d m c Huawei@123
b a e
b a min-r 15 min 15
frr
l level-2
int lo0
is e 1
int g0/0/0
i e 1
i co 4
i c p
i p 2
i a m c Huawei@123
mp 
mp ld
i ldp-s
m m 1382

- 写完后删除i co4复制到另外两个口
int g0/0/1
i e 1
i co 4
i c p
i p 2
i a m c Huawei@123
mp 
mp ld
i ldp-s
m m 1382

int g0/0/2
i e 1
i co 4
i c p
i p 2
i a m c Huawei@123
mp 
mp ld
i ldp-s
m m 1382

- 整体只修改r-id net ml 为2，3，4，5，6复制到另外五个pe

r i 2.0.0.2
bfd
mpls-p
m l 2.0.0.2
mp 
m b e
m b h
m b min-r 15 min 15
mp ld
is 1
i level-2
co wide
ne 49.0001.0020.0000.0002.00
d m c Huawei@123
b a e
b a min-r 15 min 15
frr
l level-2
int lo0
is e 1
int g0/0/0
i e 1
i co 4
i c p
i p 2
i a m c Huawei@123
mp 
mp ld
i ldp-s
m m 1382

int g0/0/1
i e 1
i co 4
i c p
i p 2
i a m c Huawei@123
mp 
mp ld
i ldp-s
m m 1382

int g0/0/2
i e 1
i co 4
i c p
i p 2
i a m c Huawei@123
mp 
mp ld
i ldp-s
m m 1382

## 开始配置pe的mp-bgp
### 配置XPE1
bgp 65000
r 1.0.0.1
un de ip
g rr in
p rr con lo0
p rr p c Huawei@123
p rr b e
p rr b min-r 15 min 15
p 2.0.0.2 g rr
p 3.0.0.3 g rr
p 5.0.0.5 g rr
ipv4 vpnv4
un p v
p rr e
p rr re
re c 1.0.0.1
p 2.0.0.2 e
p 3.0.0.3 g rr
p 5.0.0.5 g rr
q
q
ip v OA 
r 65000:1
v 1:1 e
v 2:2 i
### 复制后修改配置xpe2
bgp 65000
r 2.0.0.2
un de ip
g rr in
p rr con lo0
p rr p c Huawei@123
p rr b e
p rr b min-r 15 min 15
p 1.0.0.1 g rr
p 4.0.0.4 g rr
p 6.0.0.6 g rr
ipv4 vpnv4
un p v
p rr e
p rr re
re c 2.0.0.2
p 1.0.0.1 e
p 4.0.0.4 g rr
p 6.0.0.6 g rr
q
q
ip v OA 
r 65000:2
v 1:1 e
v 2:2 i

### 修改后配置洽其他pe
bgp 65000
r 3.0.0.3
un de ip
p 1.0.0.1 a 65000
p 1.0.0.1 con lo0
p 1.0.0.1 p c Huawei@123
p 1.0.0.1 b e
p 1.0.0.1 b min-r 15 min 15
ipv4 vpnv4
p 1.0.0.1 e
q
q
ip v OA 
r 65000:3
v 1:1 e
v 2:2 i
ip v R&D
r 65000:4
v 3:3 e
v 4:4 i

bgp 65000
r 4.0.0.4
un de ip
p 2.0.0.2 a 65000
p 2.0.0.2 con lo0
p 2.0.0.2 p c Huawei@123
p 2.0.0.2 b e
p 2.0.0.2 b min-r 15 min 15
ipv4 vpnv4
p 2.0.0.2 e
q
q
ip v OA 
r 65000:5
v 1:1 e
v 2:2 i
ip v R&D
r 65000:6
v 3:3 e
v 4:4 i

bgp 65000
r 5.0.0.5
un de ip
p 1.0.0.1 a 65000
p 1.0.0.1 con lo0
p 1.0.0.1 p c Huawei@123
p 1.0.0.1 b e
p 1.0.0.1 b min-r 15 min 15
ipv4 vpnv4
p 1.0.0.1 e
q
q
ip v OA_In
r 65000:7
v 1:1 i
ip v OA_Out
r 65000:8
v 2:2 e
ip v R&D
r 65000:9
v 4:4 e
v 3:3 i


bgp 65000
r 6.0.0.6
un de ip
p 2.0.0.2 a 65000
p 2.0.0.2 con lo0
p 2.0.0.2 p c Huawei@123
p 2.0.0.2 b e
p 2.0.0.2 b min-r 15 min 15
ipv4 vpnv4
p 2.0.0.2 e
q
q
ip v OA_In
r 65000:10
v 1:1 i
ip v OA_Out
r 65000:11
v 2:2 e
ip v R&D
r 65000:12
v 4:4 e
v 3:3 i

退出进入多执行
dis mp ls 查看b 截图

## 开始配置ce x出口
### x出口1
int g2/0/0
un por
i a 10.20.1.1 30
int g2/0/1
un por
i a 10.20.1.5 30
### x出口2
int g2/0/0
un por
i a 10.20.1.9 30
int g2/0/1
un por
i a 10.20.1.6 30
### y出口
int g2/0/0
un por
int g2/0/0.10
i b v vpn2
d t v 10
a b e
i a 10.20.2.1 30
int g2/0/0.20
i b v vpn3
d t v 20
a b e
i a 10.20.2.5 30

int g2/0/1
un por
int g2/0/1.10
i b v vpn2
d t v 10
a b e
i a 10.20.2.9 30
int g2/0/1.20
i b v vpn3
d t v 20
a b e
i a 10.20.2.13 30


### z出口
ip v OA
r 65004:1
ip v R&D
r 65004:2
int g2/0/0
un por
int g2/0/0.10
i b v OA
d t v 10
a b e
i a 10.20.3.1 30
int g2/0/0.11
i b v OA
d t v 11
a b e
i a 10.20.3.5 30
int g2/0/0.20
i b v R&D
d t v 20
a b e
i a 10.20.3.9 30

int g2/0/1
un por
int g2/0/1.10
i b v OA
d t v 10
a b e
i a 10.20.3.13 30
int g2/0/1.11
i b v OA
d t v 11
a b e
i a 10.20.3.17 30
int g2/0/1.20
i b v R&D
d t v 20
a b e
i a 10.20.3.21 30
配置环回口
int lo0
i b v OA
i a 10.3.101.254 24

int lo1
i b v R&D
i a 10.3.100.254 24

int lo2
i b v R&D
i a 10.3.99.254 24





## 配置x出口ospf引入
### 出口1
ospf 1
 a 0
 n 10.20.1.5 0.0.0.0
 q
 de co in ty 1
 im bgp ty 1 ta 100
 q
ip ip-p G p 10.1.101.0 24
ip ip-p G p 10.1.102.0 24
ip ip-p G p 10.1.103.0 24
ip ip-p G p 10.1.104.0 24
ip ip-p G p 10.1.105.0 24

rou ob d n 10
if ta 100
rou ob d n 20
if ip-p G
rou ob p n 30
bgp 65001
im ospf 1 rou ob

改为10.20.1.6配置2

### 出口2
ospf 1
 a 0
 n 10.20.1.6 0.0.0.0
 q
 de co in ty 1
 im bgp ty 1 ta 100
 q
ip ip-p G p 10.1.101.0 24
ip ip-p G p 10.1.102.0 24
ip ip-p G p 10.1.103.0 24
ip ip-p G p 10.1.104.0 24
ip ip-p G p 10.1.105.0 24

rou ob d n 10
if ta 100
rou ob d n 20
if ip-p G
rou ob p n 30
bgp 65001
im ospf 1 rou ob

## 给pe配置med选路
### xpe
rou oa p n 10
ap cost- i
bgp 65000
ipv4 v OA
p 10.20.1.1 rou oa e

rou oa p n 10
ap cost 12
bgp 65000
ipv4 v OA
p 10.20.1.9 rou oa e

### ype
rou oa p n 10
ap cost- i
rou rd p n 10
ap cost 12
bgp 65000
ipv4 v OA
p 10.20.2.1 rou oa e
ipv4 v R&D
p 10.20.2.5 rou rd e

rou oa p n 10
ap cost 12
rou rd p n 10
ap cost- i
bgp 65000
ipv4 v OA
p 10.20.2.9 rou oa e
ipv4 v R&D
p 10.20.2.13 rou rd e
### zpe
rou oa p n 10
ap cost- i
rou rd p n 10
ap cost 12
bgp 65000
ipv4 v OA_In
p 10.20.3.1 rou oa e
ipv4 v R&D
p 10.20.3.9 rou rd e

rou oa p n 10
ap cost 12
rou rd p n 10
ap cost- i
bgp 65000
ipv4 v OA_In
p 10.20.3.13 rou oa e
ipv4 v R&D
p 10.20.3.21 rou rd e

## 配置vpn frr
ip ip-p vpn p 5.0.0.5 32
rou vpn p n 10
if ip ne ip-p vpn
ap ba 6.0.0.6
ip vpn OA
vpn frr rou vpn

## 在y出口中过滤掉给vpn2的默认路由
ip ip-p def d 0.0.0.0 0
ip ip-p def p 0.0.0.0 0 le 32

bgp 65003
ipv4 v vpn 2
p 10.20.2.2 ip-p def e
r 10.20.2.10 ip-p def e


开始查看结果 
在xpe
di ip ro v xxx

在ype
di ip ro v OA 10.3.101.0 V
shut g0/0/2看现象

在x e1
tracert -a 10.1.0.1 10.100.2.1

xpe
di ip ro 5.0.0.5 v

shu g0/0/2
tracert -a 1.0.0.1 5.0.0.5
un shu