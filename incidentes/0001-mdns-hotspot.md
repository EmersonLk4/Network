# Incidente 0001 — O servidor não é encontrado pelo nome na rede do hotspot

> **Data:** 2027-01-02 · **Fase:** 00 · **Estado:** Resolvido (Tailscale)

## Sintoma

O IP do `svr` muda a cada sessão do hotspot do telemóvel. O acesso pelo nome (`svr.local`) não funcionava, embora o `ping` por IPv4 respondesse.

## Contexto

- Rede: hotspot de telemóvel, 2,4 GHz, DHCP, CGNAT.
- Servidor: Ubuntu Server 26.04 com `avahi-daemon` (mDNS).
- Cliente: Windows 11.

## Hipóteses

1. O avahi não está a publicar o nome.
2. A firewall do servidor bloqueia a porta 5353/udp.
3. O hotspot isola os clientes.
4. O hotspot bloqueia multicast.
5. O Windows descarta a resposta (perfil de rede público).

## Testes e evidências

| Teste | Comando | Resultado |
|---|---|---|
| Publicação local | `avahi-resolve -4 -n svr.local` | Resolve o IPv4: o avahi funciona |
| Unicast IPv4 | `ping <IP do svr>` (Windows) | Responde: não há isolamento de clientes |
| Pergunta mDNS chega ao servidor | `sudo tcpdump -ni wlp1s0 udp port 5353` | Chegam as perguntas do PC e o `svr` responde por multicast |
| Resposta chega ao PC | `Resolve-DnsName svr.local -Type A` | Falha; o PC repete a pergunta |
| IPv6 link-local | `ping fe80::…%6` (Windows) | Destination host unreachable |

## Causa

O hotspot do telemóvel deixa passar multicast do PC para o servidor, mas não do servidor para o PC, e bloqueia IPv6 entre os clientes. Só o unicast IPv4 funciona entre os dois aparelhos.

## Solução

Tailscale nos dois aparelhos: o `svr` passou a ter nome (MagicDNS) e IP fixos, com ligação direta dentro da rede local (`tailscale ping svr` → `via <IP local>:41641`). A firewall permite SSH na interface `tailscale0` e mantém `LIMIT 22/tcp` como recurso na rede local. O avahi foi desativado.

## Lições aprendidas

- `tcpdump` nos dois lados separa rapidamente «a pergunta não chega» de «a resposta não volta».
- Hotspots móveis tratam multicast e IPv6 de forma imprevisível; não se deve depender deles.
- Uma VPN de malha (Tailscale) resolve IP dinâmico e CGNAT sem abrir portas.
