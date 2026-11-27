# Hegyvidek panzio halozata
A **panzio halozata** "Cisco Packet Tracerben"  raktuk ossze

## Eszkozok
- R0 -panzio
- R1 - szolgaltato
- R2 - kavezo
- [Cisco dokumentáció](https://www.cisco.com)


## Cimzes
| Halozat | Cim | Atjaro|
| --- | --- | --- |
| Recepció (VLAN 10) | `192.168.10.0/24` | `192.168.10.1` |
| Vendég (VLAN 20) | `192.168.20.0/24` | `192.168.20.1` |
| Szerver (VLAN 30) | `192.168.30.0/24` | `192.168.30.1` |
| Kávézó | `192.168.40.0/24` | `192.168.40.1` |

## NAT beallitasok

```
access-list 1 permit 192.168.10.0 0.0.0.255
ip nat inside source list 1 interface g0/2 overload

```

## Teendok
- [x] Pat a belso halozatnak
- [x] Statikus Nat
- [ ] Vendeg wifi jelszo
