# Ficha técnica — `svr`

> Versão sanitizada: sem endereços MAC nem IPs Tailscale.

## Hardware

| Item | Valor |
|---|---|
| Modelo | MECHREVO R14P Series (portátil) |
| Processador | AMD Ryzen 5 7430U, 6 núcleos / 12 threads |
| Memória | 8 GB (6,7 GiB utilizáveis; a gráfica integrada reserva o resto) |
| Armazenamento | SSD NVMe 256 GB |
| Rede | Wi-Fi `wlp1s0`, Ethernet `enp2s0` (sem cabo) |

## Sistema

| Item | Valor |
|---|---|
| Distribuição | Ubuntu Server 26.04.1 LTS, sem interface gráfica |
| Kernel | 7.0.0-56-generic |
| Partições | `/boot/efi` 1 GB (FAT32), `/boot` 2 GB (ext4), `/` LVM ~235 GB (ext4), sem encriptação |
| Rede | Netplan com systemd-networkd |
| Firmware | UEFI CA 2023 e dbx 20260707 (atualizados em 02/01/2027); Secure Boot desativado |

## Acesso e segurança

| Item | Configuração |
|---|---|
| SSH | Só por chave; sem login de root; `AllowUsers emersonlk`; `MaxAuthTries 3` ([config](../fases/00-preparacao/configs/10-hardening.conf)) |
| Rede de gestão | Tailscale (nome `svr` via MagicDNS) |
| Firewall | UFW: entrada negada por defeito; SSH na `tailscale0`; `LIMIT 22/tcp` na rede local ([regras](../fases/00-preparacao/configs/ufw-regras.txt)) |
| Atualizações | `unattended-upgrades` ativo |
| Serviços desativados | `avahi-daemon` |

## Limitações conhecidas

- Rede por hotspot móvel: IP dinâmico, CGNAT, multicast e IPv6 entre clientes bloqueados ([incidente 0001](../incidentes/0001-mdns-hotspot.md)).
- Disco sem encriptação: só dados de demonstração neste servidor.
- Sem espaço livre no grupo de volumes para snapshots LVM.
