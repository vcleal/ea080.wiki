Alguns comandos e procedimentos úteis para agilizar as atividades do laboratório.  
*Obs.: Considerando a utilização do Linux*

## VirtualBox

### Modos de rede

O VirtualBox permite a definição de diferentes tipo de interface de rede para a máquina virtual (Máquina>Configurações>Rede). As mais relevantes para o laboratório são as seguintes:

- *Network Address Translation (NAT):* Mais simples e sem configurações adicionais, porém limitada caso deseje acesso para a VM a partir da máquina hospedeira. A VM vai estar numa rede tipo NAT gerenciada pelo próprio VirtualBox. Útil para ter acesso à internet de dentro da VM.

- *Bridge:* A VM recebe acesso à rede em que a máquina hospedeira se encontra, através de uma conexão direta com a sua placa de rede. Pode ter acesso a internet com algumas configurações adicionais.

- *Rede exclusiva do hospedeiro (host-only):* Cria-se interface de rede virtual na máquina hospedeira, através da qual as VMs alocadas nesta rede podem se comunicar com a máquina hospedeira, e vice-versa.

### VM setup

Após importar o arquivo da máquina virtual, caso queira fazer em casa, o jeito mais fácil de acesso ssh para a VM é via uma interface de rede exclusiva do hospedeiro (host-only), como citado no roteiro. Entretanto caso deseje conectar à internet a partir da VM, sugere-se criar também uma interface NAT, dessa forma nas configurações de rede da máquina virtual, habilite dois adaptadores, um *host-only* e outro *NAT*.
Se não existir opção para *host-only*, é necessário criar uma nas preferências do VirtualBox (*Arquivo>Preferências>Rede*). Configure um IP se desejar, podendo também habilitar o DHCP para a VM obter um IP automático.  
**Utilizando 2 adaptadores:** Na máquina virtual edite `/etc/network/interfaces` e adicione uma entrada para o adaptador extra, e.g.
> auto eth1  
> iface eth1 inet dhcp

### Pastas compartilhadas

*Obs.: Necessário a instalação do pacote virtualbox-guest-utils ou utilização da imagem guest additions.*  
Na máquina virtual, execute:
```bash
sudo apt-get update
sudo apt-get install virtualbox-guest-utils
```

É possível configurar pastas compartilhadas entre a máquina local e a virtual, e assim compartilhar arquivos entre ambas de uma maneira mais simples.  
Nas configurações da VM (>Pastas compartilhadas), pode-se configurar pastas temporárias ou permanentes, estas pastas são caminhos para um diretório da máquina local que serão montados na máquina virtual.  
Após configurar no VirtualBox (caso montagem automática), dentro da VM deve executar o seguinte comando:
```bash
sudo usermod -aG vboxsf mininet
```
A pasta compartilhada estará montada na máquina virtual em `/media/sf_<nome_escolhido>` após fazer o login novamente.

Também é possível montar um diretório da máquina virtual na máquina local utilizando o pacote `sshfs`, que será explicado mais adiante.

### CLI (alternativo)

###### Pasta Compartilhada
Para adicionar uma pasta compartilhada permanente e montar automaticamente:
```bash
vboxmanage sharedfolder add "nome da VM" --name "nome escolhido" --hostpath "/path/local --automount"
```
###### Inicializar
Caso não deseje utilizar a interface do VirtualBox, pode-se iniciar a máquina virtual pela linha de comando da máquina local:
```bash
vboxmanage startvm "nome da VM" --type headless
```
###### Salvar estado
Parar a máquina e salvar o estado atual no disco.
```bash
vboxmanage controlvm "nome da VM" savestate
```
###### Desligar
E desligar:
```bash
vboxmanage controlvm "nome da VM" acpipowerbutton
```

### Dentro da máquina virtual

###### Usando modo host-only

Supondo o adaptador de rede host-only padrão *vboxnet0* com IP 192.168.56.1/24.  
Caso não utilize o DHCP, para definir os parâmetros da interface como feito em aula:
```bash
sudo ifconfig eth0 192.168.56.2 netmask 255.255.255.0
```
Para ser permanente deve-se editar o arquivo `/etc/network/interfaces` e adicionar a configuração desejada para o adaptador, e.g.
> auto eth0  
> iface eth0 inet static  
> address 192.168.56.2  
> netmask 255.255.255.0

###### Usando modo bridge

No lab 1 usamos o modo bridge de rede para a VM configurando o IP via terminal, entretanto não foi uma configuração permanente caso a máquina seja desligada. Assim como no caso do host-only, para ser permanente e adicionalmente ter acesso à internet do laboratório deve-se editar o arquivo `/etc/network/interfaces`. Exemplo para máquina física com IP 10.0.0.110, adicionando 80 ao último octeto do IP:
> auto eth0  
> iface eth0 inet static  
> address 10.0.0.190  
> netmask 255.255.254.0  
> gateway 10.0.1.26  
> dns-nameservers 143.106.8.30 143.106.8.29  
> dns-search fee.unicamp.br  

*Obs.: após editar uma interface nesse arquivo, desabilite (```sudo ifdown eth0```)  e habilite (```sudo ifup eth0```) a interface novamente para elas terem efeito.*

## Acesso SSH

Com o IP configurado utlizamos o seguinte comando para acessar o shell da máquina virtual com IP 192.168.56.2:
```bash
ssh -Y mininet@192.168.56.2
```
Mas podemos facilitar o acesso ssh para a máquina virtual criando o arquivo `.ssh/config` no home da máquina local.
> Host mininet  
> User mininet  
> Hostname 192.168.56.2

E assim acessar com:
```bash
ssh -Y mininet
```
Pode-se também adicionar uma entrada em `/etc/hosts` definindo um nome para o IP da máquina virtual, e.g.
> 192.168.56.2  mininet

E substituir a utilização do IP pelo nome definido, exemplos:
```bash
ping mininet
ssh -Y mininet@mininet
```
###### Acesso sem senha
Outra facilidade é fazer o acesso sem a necessidade de digitar a senha todo login. Para isso deve-se seguir o seguinte procedimento na máquina local:

- Gerar chave de autenticação (caso não já tenha)

    ```bash
    ssh-keygen
    ```

    *Obs.:* Usar opções padrão para local do arquivo e senha vazia (só pressionar *enter*).
    
- Copiar chave pública para máquina virtual

    ```bash
    ssh-copy-id -i ~/.ssh/id_rsa.pub mininet@<IP> 
    ```

## Montar diretório da máquina virtual

Como mencionado antes é possível montar na máquina local um diretório da máquina virtual para facilitar o acesso e cópia de arquivos, mas para isso é necessário o pacote `sshfs`.
* Instale o pacote na sua máquina local. No caso do Ubuntu:
```bash
sudo apt install sshfs
```
* Para executar:
```bash
sshfs [user@]hostname:[directory] mountpoint
```
Com o *mountpoint* sendo um diretório possuído pelo usuário na máquina local, dessa forma, para montar o home da máquina virtual do mininet, no diretório local *mininet* no home:
```bash
sshfs mininet@<IP>:/home/mininet ~/mininet
```

Para desmontar o sistema de arquivos montado na máquina local:
```bash
fusermount -u ~/mininet
```

## Mininet-WiFi

### Instalação

O Mininet-WiFi pode ser instalado na VM do Mininet inicial que utilizamos no lab ou que vocês usaram em casa, caso não desejem descarregar outra VM. O procedimento é o seguinte:

*Obs.: instalação pode ser mais rápida se trocarmos os mirrors dos repositórios em `/etc/apt/sources.list` para http://mirror.unesp.br/ubuntu/ ou outro que acharem com melhor download.*

1. Configure a internet dentro da VM (explicado nesse texto mais acima)  
2. Atualize lista de pacotes do repositório

    ```bash
    sudo apt-get update
    ```  
3. Clone do repositório oficial

    ```bash 
    git clone https://github.com/intrig-unicamp/mininet-wifi
    ```  
4. Execute o script de instalação dentro do diretório clonado com as opções desejadas

    ```bash
    sudo mininet-wifi/util/install.sh -Wnl
    ```  
