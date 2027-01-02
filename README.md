# Infrastructure & Networking Lab

Um laboratório prático para aprender, experimentar e construir conhecimentos em Linux, redes, administração de sistemas, virtualização e segurança informática.

## Sobre o projeto

Este repositório documenta a construção e evolução de um laboratório pessoal de infraestrutura e redes. O objetivo não é apenas aprender conceitos teóricos, mas colocá-los em prática através de configurações reais, testes, troubleshooting e pequenos projetos.

A filosofia é simples: aprender fazendo, experimentar sem medo de errar, identificar e corrigir problemas, documentar cada experiência e construir uma infraestrutura funcional progressivamente.

## Ambiente de laboratório

| Componente | Informação |
|---|---|
| Servidor | `svr` — Ubuntu Server 26.04.1 LTS ([ficha técnica](servidor/ficha-tecnica.md)) |
| Acesso remoto | SSH só por chave, através de Tailscale |
| Rede | Hotspot móvel (IP dinâmico, CGNAT) |
| Cliente | PC Windows com VS Code Remote-SSH |

## Roadmap

| Fase | Tema | Estado |
|---|---|---|
| 00 | [Preparação do laboratório](fases/00-preparacao/README.md) | Concluída |
| 01 | [Fundamentos de Linux](fases/01-fundamentos-linux/README.md) | Por iniciar |
| 02 | [Redes vistas por dentro](fases/02-redes-por-dentro/) | Por iniciar |
| 03 | [Serviços de rede](fases/03-servicos-de-rede/) | Por iniciar |
| 04 | [Virtualização e contentores](fases/04-virtualizacao-contentores/) | Por iniciar |
| 05 | [Segurança informática](fases/05-seguranca/) | Contínuo |
| 06 | [Projeto final](fases/06-projeto-final/) | Planeado |

## Estrutura do repositório

| Pasta | Conteúdo |
|---|---|
| `fases/` | Um documento por fase, com `registos/` (saídas de comandos) e `configs/` (configurações sanitizadas) |
| `servidor/` | Ficha técnica do servidor |
| `incidentes/` | Problemas reais: sintoma, diagnóstico, causa e solução |
| `diario/` | Notas curtas por data |
| `templates/` | Modelos para fases e incidentes |

## Metodologia

Cada exercício segue, sempre que possível, o ciclo **Understand → Build → Test → Break → Troubleshoot → Document**. O objetivo é que cada exercício produza algo concreto e verificável.

## Tecnologias e ferramentas

| Categoria | Ferramentas |
|---|---|
| Sistema operativo | Ubuntu Server, Linux |
| Administração | SSH, tmux, htop, systemctl |
| Redes | iproute2, ping, traceroute, tcpdump, Tailscale |
| Análise de rede | Wireshark, Nmap |
| Serviços | Nginx, DNS, DHCP |
| Segurança | UFW, nftables, Fail2ban |
| Virtualização | KVM, QEMU |
| Contentores | Docker, Docker Compose |
| Monitorização | Prometheus, Grafana |
| Versionamento | Git, GitHub |

## Regras do repositório

- Nunca entram segredos: chaves privadas, senhas, tokens, ficheiros `.env`.
- Endereços MAC, IPs Tailscale e endereços `fe80::` são substituídos por marcadores antes do commit.
- Capturas de rede (`.pcap`) só em versões sanitizadas.

## Recursos de aprendizagem

Linux Journey · OverTheWire: Bandit · Cisco Networking Academy · TryHackMe · Ubuntu Server Documentation · Docker Documentation

---

<p align="center"><b>Learn. Build. Break. Fix. Document. Repeat.</b><br><sub>Building knowledge, one lab at a time.</sub></p>
