# Fase 1: Fundamentos de Linux

Ficheiros e permissões: ls, cd, cp, mv, rm, chmod, chown, find
Texto: cat, less, grep, sed, awk, nano/vim
Utilizadores e sudo: adduser, usermod, /etc/passwd, /etc/sudoers
Processos e serviços: ps, top, systemctl, journalctl
Pacotes: apt install/remove/search
-----------------------------------------------------------------------
"Exercício: cria um utilizador aluno, uma pasta partilhada /srv/lab com permissões só para um grupo, e escreve um script que regista a data e o uso de disco num ficheiro"1. Análise do enunciado (decomposição)

O enunciado tem 3 sub-problemas independentes que se ligam no fim:
A. Utilizador aluno;	Quem? Com que grupo?
B. Pasta /srv/lab só para um grupo;	Que grupo? Que modo? Que dono?
C. Script que regista data + uso de discoç	Onde corre? Onde escreve? Quem executa?

Perguntas a responder antes de escrever um comando:
"Só para um grupo" → grupo dedicado (não usar sudo nem adm, que têm outros poderes). Vou criar labteam.
"Permissões só para o grupo" → o dono também precisa de acesso (root, para administrar) mas o aluno só deve entrar via grupo. Modo 2770:
* 2 = setgid (ficheiros criados dentro herdam o grupo labteam, não o grupo primário de quem cria)
* 770 = dono rwx, grupo rwx, outros ---
"Regista em ficheiro" → o ficheiro de log vive dentro de /srv/lab, para herdar as mesmas permissões. O script deve ser executável pelo grupo, não por todos.
Onde colocar o script? → /usr/local/bin/log_disk.sh (convenção: scripts locais vão aqui, e está no PATH). Dono root:labteam, modo 750.
