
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


int g0/0/3 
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

int lo0
isis enable

bfd
 mpls-passive
mpls lsr-id 1.0.0.1
mpls
 mpls bfd enable
 mpls bfd-trigger host
mpls bfd min-rx 15 min-tx 15
mpls ldp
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
