Os pré-requisitos para instalação do servidor Zabbix são descritos no manual (https://www.zabbix.com/documentation/current/pt/manual/installation/requirements), entretanto, a fim de facilitar, é apresentado um resumo dos itens necessários:

# Pré-requisitos Físicos

Segundo a documentação do Zabbix, para sua instalação são necessárias as seguintes configurações de Hardware da máquina:
* Memória RAM: Mínimo de 128 MB (pode ser necessário aumentar de acordo com a quantidade de hosts e parâmetros monitorados);
* Disco: Mínimo de 256 MB disponíveis (pode ser necessário aumentar de acordo com a quantidade de hosts e parâmetros monitorados);
* CPU: Quantidade relativa a quantidade de parâmetros monitorados e da \emph{engine} do SGBD. Em uma configuração mínima (que se aplica a este caso) com uma plataforma CentOS (ou similitar) com menos de 500 \emph{hosts} monitorados é necessário uma CPU de até 2 cores;
* Portas usbs para fins diversos.

Além disso, embora não citados na documentação são necessárias as seguintes características no que se refere ao Hardware da máquina:

* Conector fêmea RJ-45: Para conectar o servidor ao \emph{Switch} de rede;
* Conector fêmea de vídeo (HDMI, VGA ou outro): Caso queira exibir os gráficos em um segundo monitor, como é de costume para esse tipo de aplicação;


# Pré-requisitos Lógicos

Os pré-requisitos lógicos iniciais são descritos no momento do download do Zabbix (https://www.zabbix.com/download). Para este procedimento foram usados as seguintes versões:

* Zabbix 4.4;
* Sistema Operacional: Ubuntu 18.04 (BIONIC);
* Servidor MySQL;
* Servidor Apache.

Nos pré-requisitos adicionais referenciam também:

* Servidor PHP.

# Instalação do Zabbix Back-End

Para a reprodução deste passo a passo foi utilizado o manual de instalação do zabbix disponível no item 4.4.2 do manual do zabbix com algumas adaptações. (Disponível em https://www.zabbix.com/documentation/4.4/manual/installation)

#1. Baixou-se o pacote de instalacao digitando o comando abaixo no terminal do Linux:
    
    wget https://repo.zabbix.com/zabbix/4.4/ubuntu/pool/main/z/zabbix-release/zabbix-release_4.4-1%2Bbionic_all.deb

#2. Instalacao do pacote com o comando abaixo:

    dpkg -i zabbix-release_4.4-1+bionic_all.deb

#3. Atualizacao dos repositorios com o comando:

    apt-get update

#4. Instalacao do banco de dados, o qual decidiu-se usar o banco de dados mysql:

    apt-get install mysql-server

#5. Instalacao do pacote do Zabbix server com suporte ao banco de dados Mysql

    apt-get install zabbix-server-mysql

#6. Em seguida e necessario fazer login no banco de dados com o comando abaixo. 

    mysql -u root -p enter

#Obs.: Com este comando entra-se na console do Mysql e pedi a senha. Deve-se digitar somente enter. Por padrão a senha vem em branco, por isso somente enter. Do contrario deve-se digitar a senha do root que foi configurada no mysql.

#7. Na console do Mysql deve-se digitar os comandos abaixo para criar o banco de dados com o nome zabbix e senha zabbix.

    create database zabbix;
    create user 'zabbix'@'localhost' identified by 'zabbix';
    grant all privileges on zabbix.* to zabbix@localhost;
    flush privileges;
    quit;

#8. Novamente no console do Linux, deve-se digitar os comandos abaixo, para criar as tabelas na base de dados zabbix:

    cd /usr/share/doc/zabbix-server-mysql
    zcat create.sql.gz | mysql -u zabbix zabbix
      
#9. Para atender as caracteristicas do servidor instalado e necessario editar o arquivo de configuracao do Zabbix Server e deixar os parametros conforme abaixo:

    vi /etc/zabbix/zabbix_server.conf
    DBHost=localhost
    DBName=zabbix
    DBUser=zabbix
    DBPassword=zabbix
      
#10. Agora precisa-se instalar os pacotes do PHP, necessários para o front-end do Zabbix.

#Segundo os pre-requisitos da documentacao do Zabbix (https://www.zabbix.com/documentation/current/pt/manual/installation/requirements), para funcionar o front-end sao necessarios instalar os seguintes pacotes:

    apt-get install 
    php7.2, 
    php7.2-mysql,
    php7.2-gd, 
    php7.2-bcmath, 
    php7.2-mbstring, 
    php7.2-xml, 
    php7.2-gettext, 
    php7.2-ldap,
    ctype,
    xmlreader,
    xmlwriter,
    session,
    sockets

#Sendo que, diferente do que preve a documentação os seguintes pacotes nao sao necessarios, pois sera usado o banco de dados mysql:

   ibm_db2
   oci8
   pgsql
   sqlite3

#11. Para atender a documentacao do zabbix no que diz respeito ao frontend e do local que foi instalado e necessario alterar os seguintes parametros do php:
 
    vi /etc/php/7.2/apache2/php.ini 
   
    post_max_size = 16M  #padrão 8M
    max_execution_time = 300 #tempo de execucao maximo de um script, padrao 30
    max_input_time = 300 #tempo maximo que cada script pode gastar analisando os dados da solicitacao, padrao 60
    date.timezone = America/Sao_Paulo

#12. No arquivo /etc/zabbix/apache.conf tambem e alterado o timezone:
    
    vi /etc/zabbix/apache.conf
    
        date.timezone = America/Sao_Paulo

#13. Agora inica-se a instalacao do pacote do front-end do Zabbix

    apt-get install zabbix-frontend-php zabbix-apache-conf

#14. Reiniciar o servico do apache2 para carregar as novas configuracoes:
    
    service apache2 restart

#15. Ativar o serviço do Zabbix Server no boot. Assim, quando o sistema foi reiniciado o servico inicia apos o processo de boot da maquina:
    
    systemctl enable zabbix-server

#16. Inicia-se o serviço do Zabbix Server:
    
    service zabbix-server start

#17. Para finalizar a instalacao do zabbix e necessario instalar alguns pacotes adicionais, zabbix-agent, zabbix-get e zabbix-sender:
    
    apt-get install zabbix-agent   #agente de monitoramento zabbix, que captara dados do proprio servidor
    apt-get install zabbix-get  #eh um comando utilitario para obter dados do agente zabbix
    apt-get install zabbix-sender #eh um comando utilitário para enviar dados para o servidor zabbix

#18. Deve-se ainda realizar a instalacao do SNMP  e mibs no Servidor

    apt-get install snmp
	
    #Eh necessario instalar o snmp no servidor para realizar verificacoes de informacoes de agentes snmp que estejam na rede atraves dos utilitarios do snmp.

    apt-get install snmp-mibs-downloader

    #O mibs e a base de informacoes de gerenciamento que monitora os objetos de rede, ou seja, eh o banco de dados do snmp que seta o que sera monitorado e quais sao as informacoes relevantes que deve trazer como resultado.

#19. Foram instalados os seguintes pacotes complementarem para apoio ao monitoramento e configuracao de rede:
    
    apt-get net-tools #Ferramentas diversas de configuracao de rede no computador
    apt-get openssh-server #Servidor ssh, necessario para realizar login remoto via ssh
    apt-get traceroute #Programa que verifica o caminho que um pacote faz na rede no inicio ao destino

Foi configurado o servidor ntp para sincronizar a hora com os servidores de horas oficias do Brasil, a fim que os dados recebidos dos clientes ntp estejam com horários compatíveis com o servidor.

Para esta etapa foi seguido o manual do ntp.br disponível em https://ntp.br/guia-linux-comum.php.
