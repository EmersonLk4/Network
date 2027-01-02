# Fase 00 — Preparação do laboratório

> **Estado:** Concluída (02/01/2027)  
> **Servidor:** `svr` · Ubuntu Server 26.04.1 LTS · `emersonlk@10.208.21.32`  
> **Cliente:** PC Windows (`10.208.21.70`), na mesma rede Wi-Fi  
> **Ciclo:** Understand → Build → Test → Break → Troubleshoot → Document

## Objetivos

No fim desta fase:

1. O servidor corre o kernel mais recente e está atualizado.
2. O acesso SSH é feito **só por chave**. O login por senha e o login de `root` ficam desativados.
3. A firewall UFW está ativa e só deixa entrar SSH.
4. O fuso horário e o relógio estão certos, o que é importante para logs e tarefas agendadas.
5. As ferramentas de base e a estrutura de pastas estão instaladas.
6. O repositório da **NexCarry** está clonado com uma **deploy key só de leitura**.
7. O VS Code do PC Windows trabalha diretamente no servidor (Remote-SSH).
8. O estado inicial do servidor fica registado, para comparar nas fases seguintes.

## Porque é que isto interessa à NexCarry

O `svr` vai ser o **ambiente de staging pessoal** da NexCarry: API, PostgreSQL, Redis, SeaweedFS e o site. Antes de pôr lá qualquer serviço, a base tem de estar segura. Um servidor com login por senha ou sem firewall não deve correr nada, nem sequer dados de demonstração.

> **Regra do laboratório:** no `svr` só entram **dados de demonstração**. Nada de dados pessoais reais, segredos de produção ou chaves de pagamento. O disco não está encriptado (não há LUKS).

## Antes de começar

- **Plano de recuperação:** o `svr` é um portátil, com ecrã e teclado. Se perderes o acesso por SSH, entras localmente.
- **Regra de ouro ao mexer no SSH ou na firewall:** mantém **uma sessão SSH aberta** enquanto testas a configuração noutra. Só fechas a primeira depois de confirmares que a segunda entra.
- **Hotspot:** muda a senha do hotspot do telemóvel para uma forte (WPA2, com 12 ou mais caracteres). Isto faz-se no telemóvel.

---

## Passo 1 — Atualizar e arrancar com o kernel novo

**Understand:** o kernel `7.0.0-56` já está instalado, mas o sistema continua a usar o `7.0.0-30` até reiniciar.

**Build**

```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt autoremove -y
sudo reboot
```

**Test** (volta a entrar por SSH depois do reinício)

```bash
uname -r                 # esperado: 7.0.0-56-generic, ou mais recente
cat /var/run/reboot-required 2>/dev/null || echo "Nenhum reinício pendente"
```

## Passo 2 — Fuso horário e relógio

```bash
sudo timedatectl set-timezone Africa/Maputo
timedatectl status       # esperado: Time zone: Africa/Maputo; System clock synchronized: yes
```

> Na NexCarry, prazos como as 24 h da segunda confirmação e a tarefa diária do câmbio dependem de um relógio certo.

## Passo 3 — SSH por chave

### 3.1 Criar a chave no PC Windows (PowerShell)

```powershell
ssh-keygen -t ed25519 -C "emersonlk@pc-windows"
# Aceita o caminho por defeito (C:\Users\<tu>\.ssh\id_ed25519) e define uma frase-passe
```

### 3.2 Copiar a chave pública para o servidor

O Windows não tem `ssh-copy-id`. Este comando faz o mesmo:

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh emersonlk@10.208.21.32 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

### 3.3 Atalho no cliente

Cria ou edita `C:\Users\<tu>\.ssh\config`:

```
Host svr
    HostName 10.208.21.32
    User emersonlk
    IdentityFile ~/.ssh/id_ed25519
```

**Test:** `ssh svr` deve entrar **sem pedir a senha da conta**. Pode pedir a frase-passe da chave.

### 3.4 Desativar o login por senha (servidor)

**Understand:** o `sshd` usa o **primeiro** valor que encontra para cada opção. Os ficheiros de `/etc/ssh/sshd_config.d/` são lidos por ordem alfabética, e pode existir um `50-cloud-init.conf` com `PasswordAuthentication yes`. Um ficheiro com o prefixo `10-` é lido antes e prevalece.

```bash
ls /etc/ssh/sshd_config.d/

sudo tee /etc/ssh/sshd_config.d/10-hardening.conf > /dev/null <<'EOF'
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
AllowUsers emersonlk
MaxAuthTries 3
EOF

sudo sshd -t && echo "Configuração válida"
sudo systemctl restart ssh
```

**Test** (numa **segunda** janela, sem fechar a primeira)

```bash
# No servidor: a configuração efetiva
sudo sshd -T | grep -Ei '^(passwordauthentication|kbdinteractiveauthentication|permitrootlogin|pubkeyauthentication)'
# esperado: passwordauthentication no · kbdinteractiveauthentication no · permitrootlogin no · pubkeyauthentication yes
```

```powershell
# No PC: entrar com a chave (deve funcionar)
ssh svr
# No PC: forçar a senha (deve FALHAR com "Permission denied (publickey)")
ssh -o PubkeyAuthentication=no emersonlk@10.208.21.32
```

## Passo 4 — Firewall UFW

**Understand:** por defeito, tudo o que entra é bloqueado e tudo o que sai é permitido. Abre-se só o SSH, com `limit`, que trava tentativas repetidas vindas do mesmo IP.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw limit 22/tcp comment 'SSH com limite de tentativas'
sudo ufw enable
sudo ufw status verbose
```

Resultado esperado:

```
Status: active
Default: deny (incoming), allow (outgoing), deny (routed)
22/tcp    LIMIT IN    Anywhere    # SSH com limite de tentativas
```

> **Nota para a Fase 04:** o Docker escreve as suas próprias regras no nftables/iptables, e **as portas publicadas por contentores podem contornar a UFW**. Quando a stack da NexCarry chegar, publica as portas só em `127.0.0.1` e expõe apenas o Nginx.

> **Mais tarde:** quando houver um router próprio e um IP fixo, restringe o SSH à rede local (`sudo ufw limit from 192.168.X.0/24 to any port 22 proto tcp`). Com o hotspot, a sub-rede muda e essa regra pode deixar-te de fora.

## Passo 5 — Atualizações automáticas

```bash
systemctl status unattended-upgrades --no-pager
cat /etc/apt/apt.conf.d/20auto-upgrades
# esperado: APT::Periodic::Update-Package-Lists "1"; APT::Periodic::Unattended-Upgrade "1";
```

## Passo 6 — Ferramentas de base

```bash
sudo apt install -y git tmux htop curl wget ca-certificates tree jq unzip net-tools dnsutils
git config --global user.name "EmersonLk4"
git config --global init.defaultBranch main
git config --global core.autocrlf input
```

> O Docker, o Node e a stack da NexCarry **não** entram nesta fase. Chegam na Fase 04, em contentores.

## Passo 7 — Estrutura de pastas

```bash
mkdir -p ~/lab ~/projects ~/backups
tree -L 1 ~
```

| Pasta | Conteúdo |
|---|---|
| `~/lab` | Repositório deste laboratório: notas e ficheiros de cada fase |
| `~/projects/nexcarry` | Clone só de leitura da NexCarry (Passo 8) |
| `~/backups` | Backups locais. Na Fase 01, os backups da base de dados de staging vão para aqui |

## Passo 8 — NexCarry: clone com deploy key só de leitura

**Understand:** uma deploy key dá acesso a **um único repositório**. Se desativares a escrita, o servidor pode fazer `pull` mas nunca `push`. Se o `svr` for comprometido, a tua conta do GitHub e os outros repositórios ficam protegidos.

### 8.1 Criar a chave no servidor

```bash
ssh-keygen -t ed25519 -f ~/.ssh/nexcarry_deploy -C "svr-deploy-nexcarry-leitura"
cat ~/.ssh/nexcarry_deploy.pub
```

> Sem frase-passe é aceitável neste caso, porque a chave só lê um repositório. Com frase-passe é mais seguro, mas obriga a escrevê-la em cada `git fetch`.

### 8.2 Registar no GitHub

Em `EmersonLk4/nexcarry` › **Settings** › **Deploy keys** › **Add deploy key**:
- Title: `svr — leitura`;
- Key: cola o conteúdo de `nexcarry_deploy.pub`;
- **«Allow write access» desmarcado.**

### 8.3 Atalho e clone

```bash
cat >> ~/.ssh/config <<'EOF'
Host github-nexcarry
    HostName github.com
    User git
    IdentityFile ~/.ssh/nexcarry_deploy
    IdentitiesOnly yes
EOF
chmod 600 ~/.ssh/config

ssh -T git@github-nexcarry
# esperado: "Hi EmersonLk4/nexcarry! You've successfully authenticated, but GitHub does not provide shell access."

git clone git@github-nexcarry:EmersonLk4/nexcarry.git ~/projects/nexcarry
cd ~/projects/nexcarry && git log --oneline -3
```

**Test (a escrita tem de falhar)**

```bash
cd ~/projects/nexcarry
git switch -c teste-leitura && git commit --allow-empty -m "teste" && git push -u origin teste-leitura
# esperado: ERROR: The key you are authenticating with has been marked as read only.
git switch main && git branch -D teste-leitura
```

> Não copies nenhum `.env` da NexCarry nesta fase. Os segredos de staging chegam na Fase 01, com permissões `600` e um utilizador de serviço próprio.

## Passo 9 — VS Code no servidor (Remote-SSH)

1. No PC, instala a extensão **Remote - SSH** (Microsoft).
2. `Ctrl+Shift+P` › **Remote-SSH: Connect to Host…** › `svr`.
3. Abre a pasta `~/projects/nexcarry` ou `~/lab`.

**Test:** `htop` no servidor mostra o processo `node` do VS Code Server. Regista quanta memória usa (costuma rondar algumas centenas de MB). Conta para o orçamento dos 8 GB.

## Passo 10 — Registar o estado inicial

```bash
{
  echo "# Estado inicial — $(date -Iseconds)"
  hostnamectl; echo
  uname -r; uptime; echo
  free -h; echo
  df -h /; echo
  ip -4 a; ip route; echo
  sudo ss -tulpn; echo
  sudo ufw status verbose
} > ~/lab/fase-00-estado-inicial.txt
```

Esperado em `ss -tulpn`: só o SSH (`:22`) a escutar para fora, além dos serviços locais do sistema, como o resolver em `127.0.0.53`.

---

## Break — falhas controladas

| # | Experiência | O que observar |
|---|---|---|
| B1 | Tentar entrar por senha: `ssh -o PubkeyAuthentication=no emersonlk@10.208.21.32` | `Permission denied (publickey)` e a linha correspondente em `journalctl -u ssh -e` |
| B2 | Introduzir um erro no `10-hardening.conf` (por exemplo `PasswordAuthentication talvez`) e correr `sudo sshd -t` **sem** reiniciar | O `sshd -t` apanha o erro antes de partir o acesso. Corrige e volta a validar. |
| B3 | Fazer 5 tentativas seguidas de ligação a partir do PC | O `limit` da UFW começa a recusar. Ver em `sudo journalctl -k \| grep -i ufw` (ativa o registo com `sudo ufw logging on`) |
| B4 | Desligar e voltar a ligar o hotspot | O IP do servidor pode mudar. Confirma com `ip -4 a` no ecrã do portátil e atualiza o `HostName` em `~/.ssh/config` |

## Troubleshoot — problemas prováveis

| Sintoma | Causa provável | Verificação |
|---|---|---|
| `ssh svr` dá timeout | IP mudou, ou o hotspot isola os clientes | No portátil: `ip -4 a`; a partir do PC: `ping 10.208.21.32`; `ip neigh` no servidor |
| `Permission denied (publickey)` com a chave certa | Permissões erradas em `~/.ssh` | `ls -ld ~/.ssh` (700) e `ls -l ~/.ssh/authorized_keys` (600) |
| O login por senha continua a funcionar | Outro ficheiro em `sshd_config.d` é lido antes | `sudo sshd -T \| grep passwordauthentication` e `ls /etc/ssh/sshd_config.d/` |
| `git clone` pede senha ou falha | A deploy key não está registada, ou o atalho está errado | `ssh -vT git@github-nexcarry` |

## Document — resultados

| Verificação | Resultado esperado | Resultado obtido | Data |
|---|---|---|---|
| Kernel | `7.0.0-56-generic` ou mais recente | | |
| Fuso horário | `Africa/Maputo`, relógio sincronizado | | |
| SSH por chave | Entra sem senha da conta | | |
| SSH por senha | Recusado | | |
| Root por SSH | Recusado | | |
| UFW | Ativa; só 22/tcp com `LIMIT` | | |
| Atualizações automáticas | Ativas | | |
| Clone da NexCarry | Concluído | | |
| Push com a deploy key | Recusado (só leitura) | | |
| VS Code Remote-SSH | Ligado ao `svr` | | |

## Conclusões

*(a preencher: o que aprendi, o que correu mal e como resolvi)*

## Checklist final

- [ ] Senha do hotspot reforçada
- [ ] Servidor atualizado e no kernel novo
- [ ] Fuso horário `Africa/Maputo`
- [ ] SSH só por chave, sem root
- [ ] UFW ativa (só SSH)
- [ ] Atualizações automáticas confirmadas
- [ ] Ferramentas de base e pastas criadas
- [ ] NexCarry clonada com deploy key só de leitura (push testado e recusado)
- [ ] VS Code Remote-SSH a funcionar
- [ ] `fase-00-estado-inicial.txt` guardado
- [ ] Tabela de resultados preenchida

**Próxima fase:** [Fase 01 — Fundamentos de Linux](../01-fundamentos-linux/README.md). Inclui o utilizador de serviço `nexcarry` e o timer systemd de backup diário.
