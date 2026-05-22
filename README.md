# 📑 Grimório de Comandos do PE-CD
### Comandos Úteis do APT:
* Listar pacotes instalados: `apt list --installed`


#  GRIMÓRIO DO DESENVOLVEDOR LINUX - PE-CD EDITION

Este repositório é um cofre indestrutível focado em comandos nativos, automação de infraestrutura no Debian/Arch, customização avançada do Tilix/GNOME Shell, ambiente de desenvolvimento e logs de campo em tempo real.




## Índice Tático* [01. Comandos Básicos e Sistema](#-01-comandos-básicos-e-sistema)* [02. Gerenciamento de Pacotes (Debian vs Arch)](#-02-gerenciamento-de-pacotes-debian-vs-arch)* [03. Ecossistema GNOME Shell & Customização](#-03-ecossistema-gnome-shell--customiza%C3%A7%C3%A3o)* [04. Redes, Discos e Redirecionamento](#-04-redes-discos-e-redirecionamento)* [05. Docker & Infraestrutura de Containers](#-05-docker--infraestrutura-de-containers)* [06. Stack Node.js, NPM e Python (Sem Sudo)](#-06-stack-nodejs-npm-e-python-sem-sudo)* [07. Logs, Solução de Problemas e Git](#-07-logs-solu%C3%A7%C3%A3o-de-problemas-e-git)* [08. Histórico e Registros de Campo do Terminal](#-08-hist%C3%B3rico-e-registros-de-campo-do-terminal)



---## 📂 01. Comandos Básicos e Sistema### Informações de Baixo Nível```bash

uname -a                             # Todas as info do kernel  

uname -r                             # Versão do kernel  

hostname                             # Nome da máquina  

hostname -I                          # IP local  

cat /etc/os-release                  # Versão da distro  

lscpu                                # Resumo completo da CPU  

lsblk                                # Árvore de discos e partições  

df -h                                # Espaço em disco (legível)  

free -h                              # Memória RAM e Swap ativa  

uptime                               # Tempo que a máquina está ligada  

whoami                               # Usuário logado atualmente  

id                                   # IDs de UID, GID e Grupos do usuário  




           Arquivos e Diretórios



 ls -la                               # Lista tudo (incluindo ocultos e permissões)  
cd /caminho                          # Navega pelos diretórios  
pwd                                  # Mostra a pasta atual  
mkdir -p pasta/subpasta              # Cria a pasta e toda a árvore de subpastas  
rm -rf pasta                         # Força a remoção recursiva (CUIDADO!)  
cp -r pasta destino                  # Copia pastas recursivamente  
mv origem destino                    # Move ou renomeia arquivos/pastas  
touch arquivo                        # Cria arquivo vazio ou atualiza a data  
cat arquivo                          # Exibe o conteúdo completo do arquivo  
less arquivo                         # Visualiza página por página (útil no Tilix)  
tail -f arquivo                      # Segue o arquivo em tempo real (Logs)








     📂 02. Gerenciamento de Pacotes (Debian vs Arch)





sudo apt update                      # Atualiza a lista de repositórios  
sudo apt upgrade -y                  # Atualiza os pacotes instalados  
sudo apt install <pacote>            # Instala pacote dos repositórios  
sudo apt remove --purge <pacote>     # Remove o app e todos os arquivos de config  
sudo apt autoremove                  # Limpa pacotes órfãos do sistema  
apt list --installed                 # Lista todos os apps instalados via APT  
sudo dpkg -i <arquivo.deb>           # Instala arquivo .deb manualmente  
dpkg -l                              # Lista detalhada via dpkg



sudo pacman -Syu                     # Atualiza o sistema completo  
sudo pacman -S <pacote>              # Instala pacote oficial  
sudo pacman -Rns <pacote>            # Remove pacote, dependências e configs  
pacman -Ss <termo>                   # Busca pacote nos servidores  
pacman -Qdt                          # Lista pacotes órfãos no Arch  
yay -S <pacote>                      # Instala pacotes do AUR via Yay



 
           📂 03. Ecossistema GNOME Shell & Customização



gnome-shell --version                # Verifica a versão atual do GNOME  
gnome-extensions list                # Lista as extensões ativas/instaladas  
gnome-extensions disable <nome>      # Desativa uma extensão específica  
gnome-extensions enable <nome>       # Ativa uma extensão específica  
gnome-extensions disable --all       # Resgate: Desativa todas as extensões  
killall -HUP gnome-shell             # Reinicia o GNOME Shell sem fechar apps  
dconf reset -f /org/gnome/           # Reset bruto do GNOME para o padrão



           Ajustes Finos (Dourado & Temas via gsettings)




# Ativar porcentagem de bateria nativa
gsettings set org.gnome.desktop.interface show-battery-percentage true  

# Mudar layout dos botões da janela (Minimizar, Maximizar, Fechar)
gsettings set org.gnome.desktop.wm.preferences button-layout ":minimize,maximize,close"  

# Customização de Cores (Accent Color Ouro)
gsettings set org.gnome.desktop.interface accent-color '#FFD700'  

# Parar serviços pesados em background (Tracker / Indexador)
systemctl --user mask tracker3 tracker3-miner-fs tracker3-extract





            💻 ATALHOS E ENGENHARIA DO TILIX



    Ctrl + Shift + T : Nova abA

    Ctrl + Shift + E : Divide o terminal Verticalmente

    Ctrl + Shift + O : Divide o terminal Horizontalmente

    Ctrl + Shift + S : Alterna Zoom na divisão atual

    Ctrl + Shift + C / V : Copiar e Colar nativo do Tilix




        Script para Grid 4x4 Automatizado (~/grid.sh):




#!/bin/bash
tilix --new-window
tilix --new-session -e "htop"
tilix --new-session -e "journalctl -f"
tilix --new-session -e "ping google.com"







            📂 04. Redes, Discos e Redirecionamento


                    Comunicação e Redes



ip a                                 # Lista interfaces e IPs locais  
ping -c 4 google.com                 # Dispara exatamente 4 pacotes de teste  
curl ifconfig.me                     # Descobre o seu IP público real  
netstat -tulpn                       # Portas TCP/UDP abertas com PID (Requer Sudo)  
ss -tulpn                            # Alternativa moderna e rápida ao netstat  
lsof -i :3000                        # Caça qual processo está travando a porta 3000




                  Manipulação de Discos e Redirecionamento





sudo fdisk -l                        # Listagem física e detalhada de partições  
du -sh * # Tamanho real de cada pasta do diretório atual  
sudo dd if=/dev/sda of=backup.img    # Clona o disco inteiro bit a bit  
comando > arquivo.txt                # Sobrescreve o arquivo com a saída  
comando >> arquivo.txt               # Adiciona ao final do arquivo (Append)  
comando > /dev/null 2>&1             # Suprime totalmente saídas e erros da CLI






              📂 05. Docker & Infraestrutura de Containers



               Gerenciamento Sem Sudo (Configuração Inicial)



sudo usermod -aG docker $USER && newgrp docker





               Comandos de Controle Diário



docker ps -a                         # Lista todos os containers (ativos e parados)  
docker images                        # Mostra as imagens armazenadas localmente  
docker run -d -p 3000:3000 <imagem>  # Roda container em background mapeando porta  
docker logs -f <container>           # Segue os logs do container em tempo real  
docker exec -it <container> bash     # Abre o terminal interativo dentro do container  
docker system prune -a --volumes     # Limpeza agressiva: apaga tudo que não está em uso






           📂 06. Stack Node.js, NPM e Python (Sem Sudo)



             Configuração do NPM Global Seguro na Home



mkdir -p ~/.npm-global  
npm config set prefix '~/.npm-global'  
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc && source ~/.bashrc




          Manipulação de Projetos (Node & Python)




node arquivo.js                      # Executa script JavaScript local  
npm init -y                          # Inicializa o package.json padrão  
npm install --save-dev <pacote>      # Instala pacotes como dependência de Dev  
pm2 start arquivo.js --name "app"    # Gerencia o processo em background via PM2  
nodemon arquivo.js                   # Monitora alterações e recarrega o app  

python3 -m venv venv                 # Cria ambiente virtual Python isolado  
source venv/bin/activate             # Ativa o ambiente virtual (venv)  
pip freeze > requirements.txt        # Exporta a lista de dependências do projeto





           📂 07. Logs, Solução de Problemas e Git




             Monitoramento pelo Journald




journalctl -f                        # Segue os logs globais do sistema em tempo real  
journalctl -p err -b 0               # Mostra apenas erros críticos desde o último boot  
sudo journalctl --vacuum-size=200M   # Compacta e apaga logs antigos até o teto de 200MB





             Git & Fluxo de Versão



git init                             # Inicializa o Git na pasta atual  
git status                           # Valida o estado dos arquivos (Essencial)  
git add .                            # Adiciona todas as modificações para a fila  
git commit -m "mensagem"             # Salva o progresso localmente  
git push -u origin main              # Faz o upload seguro via chaves SSH





 

         📂 08. Histórico e Registros de Campo do Terminal

    Nota Técnica: Esta seção armazena trechos reais capturados dos logs do sistema durante grandes atualizações e montagens de pacotes. Servindo para auditoria e histórico de comandos executados no braço.



Configurando mariadb-server (1:11.8.6-0+deb13u1) ...  
Created symlink '/etc/systemd/system/multi-user.target.wants/mariadb.service'
Running kernel seems to be up-to-date.
The processor microcode seems to be up-to-date.

# Histórico de resgate de partições e montagem de mapas:
sudo mount /dev/sda6 /mnt  
cp -r "/mnt/PE-CD/Documentos/Obsidian Vault" /home/PE-CD/  
tar -czvf backup_obsidian_$(date +%F).tar.gz "/home/PE-CD/Documentos/Obsidian Vault"
cd ~/.steam/steam/steamapps/common/Team\ Fortress\ 2/tf/maps/
unar tr_walkway_rc2.rar




Grimório mantido sob a assinatura criptográfica Ed25519 no Debian Linux.


