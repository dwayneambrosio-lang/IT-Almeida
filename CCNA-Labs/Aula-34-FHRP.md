# Aula 34 — FHRP (First Hop Redundancy Protocol)

## Notas Técnicas

### Objectivo
Compreender e configurar FHRP para redundância de gateway na primeira rede (first hop).

### Protocolos FHRP
- **HSRP** (Hot Standby Router Protocol) — proprietário Cisco
- **VRRP** (Virtual Router Redundancy Protocol) — standard RFC 5798
- **GLBP** (Gateway Load Balancing Protocol) — proprietário Cisco, balanceamento de carga

## Topologia ASCII

```
                    +-----------------+
                    |   Switch Core   |
                    +--------+--------+
                             |
              +--------------+--------------+
              |                             |
    +---------+--------+         +----------+---------+
    |   R1 (HSRP       |         |   R2 (HSRP        |
    |   Active)        |         |   Standby)        |
    |   10.0.1.1       |         |   10.0.1.2        |
    +------------------+         +-------------------+
              |                             |
              +--------------+--------------+
                             |
                    +--------+--------+
                    |  Virtual IP     |
                    |  10.0.1.254     |
                    +-----------------+
                             |
                    +--------+--------+
                    |   Hosts / PCs   |
                    |   GW: 10.0.1.254|
                    +-----------------+
```

## Comandos HSRP Ilustrativos

### Configuração R1 (Active)
```
interface GigabitEthernet0/0
 ip address 10.0.1.1 255.255.255.0
 standby 1 ip 10.0.1.254
 standby 1 priority 110
 standby 1 preempt
```

### Configuração R2 (Standby)
```
interface GigabitEthernet0/0
 ip address 10.0.1.2 255.255.255.0
 standby 1 ip 10.0.1.254
 standby 1 priority 100
 standby 1 preempt
```

### Verificação
```
show standby brief
show standby GigabitEthernet0/0
show redundancy
```

### Saída esperada (show standby brief)
```
Interface                   Grp Prio P State    Active          Standby            Virtual IP
Gi0/0                         1   110 P Active   local           10.0.1.2           10.0.1.254
```

## Checklist de Laboratório

- [ ] Configurar endereçamento IP nos routers
- [ ] Configurar HSRP no R1 (priority 110, preempt)
- [ ] Configurar HSRP no R2 (priority 100, preempt)
- [ ] Verificar estado Active/Standby
- [ ] Testar failover (desligar R1 Active)
- [ ] Verificar que R2 assume como Active
- [ ] Testar preempt quando R1 volta online
- [ ] Documentar resultados

## Aviso

⚠️ Os exemplos acima são de **laboratório** (GNS3/Packet Tracer) e precisam ser adaptados antes de utilização em produção. Os IPs, interfaces e prioridades devem ser ajustados ao ambiente real.
