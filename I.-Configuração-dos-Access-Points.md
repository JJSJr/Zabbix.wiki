# Configuração dos Access Points

## Access Point 1 adaptado - Notebook Lenovo S400

Nome: Access Point 1 - S400.

Inicialmente é necessário realizar algumas configurações básicas no dispositivo que permitirão um monitoramento mais preciso, como a configuração de um ip fixo e a configuração de um servidor de horas.

Para este dispositivo, foram definidas as seguintes configurações:

* Ip: 192.168.0.11
* Netmask: 255.255.255.0
* Gateway: 192.168.0.1

> Configuração de rede Linux

> ![ap1conf1](https://user-images.githubusercontent.com/56616347/94952672-bad7ce00-04bc-11eb-9480-4b8c2de832b8.png)

> Fonte: O Autor

Para manter correta a hora do dispositivo, de acordo com a hora do servidor zabbix foi realizado o procedimento seguindo o manual disponibilizado pela comunidade ntp Brasil (https://ntp.br/guia-linux-comum.php), do qual configura-se como servidor de horas os oficiais do Brasil.

Em seguida, inicia-se a configuração do agente snmp no notebook que simulará um dos access points, nomeado como S400 (seu modelo). É importante ressaltar que não é instalado o zabbix-agent para o dispositivo, pois como o objetivo é simular um access point, será utilizado apenas o protocolo SNMP.

Abrindo um terminal linux executa-se os seguintes comandos:

#1. Primeiramente será instalado o servico snmp e seu deamon:

    apt-get install snmpd snmp

#2. Em seguida, deve-se editar o arquivo /etc/snmpd.conf com a seguinte configuração:

    vi /etc/snmpd.conf
    
    rocommunity zabbix-joel #Apenas este item é obrigatório para o zabbix
    syslocation Lab. interno
    syscontact Joel <joel.justino@unifesp.br>

    #Esta configuração simula access point, switchs, roteadores e no-breaks

#3. Reiniciar o serviço snmp:

    /etc/init.d/snmpd restart

#4. É possível averiguar o status do serviço (deve estar active running):

    /etc/init.d/snmpd status

> Status do SNMPD

> ![ap1conf3](https://user-images.githubusercontent.com/56616347/94952667-b9a6a100-04bc-11eb-9774-9d0ea790e976.png)

> O Autor

***

Neste momento será apresentado a configuração do Access Point no Zabbix. O nome da comunidade é item essencial do arquivo de configuração do snmpd, pois é este que o referencia no servidor Zabbix. O nome do dispositivo foi escolhido de forma a caracterizá-lo plenamente, com poucas palavras, sendo access point – S400.

1. Após acessar o servidor zabbix, segue-se o seguinte caminho: [Configuração] > [Hosts] > [Criar Host]

> Configuração novo Host Zabbix passo 1 - Criando um host

> ![ap1conf4](https://user-images.githubusercontent.com/56616347/94952665-b90e0a80-04bc-11eb-9090-54e1fe07de48.png)

> Fonte: O Autor

2. Em seguida realiza-se o cadastro das informações do referido host:

* Nome do host: Access Point 1 – S400
* Grupos: Access Point (novo grupo)
* Interface SNMP: 192.168.0.11 [IP] 161
* Descrição: Notebook Lenovo S400 configurado como Access Point.

> Configuração novo Host Zabbix passo 2 - Cadastrando novo host

> ![ap1conf5](https://user-images.githubusercontent.com/56616347/94952663-b8757400-04bc-11eb-8793-5bc85bac8e14.png)

> Fonte: O Autor

3. Na aba <Macros> deve-se cadastrar a seguinte macro:

Será cadastrado o mesmo nome que foi colocado em rocommunity, no momento da configuração do snmp no dispositivo.

{{\$}SNMP{\_}COMMUNITY} => zabbix-joel

> Configuração novo Host}Zabbix passo 3 - Inclusão de Macro

> ![ap1conf6](https://user-images.githubusercontent.com/56616347/94952662-b8757400-04bc-11eb-8667-53b7d37946d6.png)

> Fonte: O Autor

4. Por fim, configura-se o template:

Neste caso, como o notebook lenovo S400 está configurado com um sistema operacional Linux, selecionou-se o template: Template OS Linux SNMPv2.

> Configuração novo Host Zabbix passo 4 – Configuração de template

> ![ap1conf7](https://user-images.githubusercontent.com/56616347/94952661-b7dcdd80-04bc-11eb-9149-c12eefe77611.png)

> Fonte: O Autor

5. Por fim, basta atualizar e estará configurado o dispositivo.

> Configuração novo \emph{Host} Zabbix passo 5 – Dispositivo configurado

> ![ap1conf8](https://user-images.githubusercontent.com/56616347/94952659-b7444700-04bc-11eb-8e44-5118f96a3311.png)

> Fonte: O Autor

6. Dentro de 1 hora é possível verificar os dados sendo recebidos pelo servidor. Basta acessar [Monitoramento] > [Gráficos]. E selecionar as seguintes opções:

Grupo: Access Points
Host: Access Point 1 – S400
Gráfico: Interface enp1s0(): Network trafic (exemplo de interface de rede cabeada, verificando o tráfego de rede).
Zoom: Última 1 hora

> Configuração novo Host Zabbix passo 6 – Visualização de dados no gráfico

> ![ap1conf9](https://user-images.githubusercontent.com/56616347/94952657-b6abb080-04bc-11eb-9fa8-669f15b42a7d.png)

> Fonte: O Autor

A fim de simular corretamente o access point, foi utilizado o recurso no sistema operacional Linux Mint que permite torná-lo um access point, transmitindo sua conexão da rede cabeada (interface enp1s0: Interface Realtek Semiconductor Co., Ltd. RTL810xE PCI Express Fast Ethernet controller) para a rede wirelless (interface wlp2s0: Interface Qualcomm Atheros AR9285 Wireless Network Adapter (PCI-Express)), assim como faz o access point em si.

> Habilitação do \emph{Access Point} 1 (S400)

> ![ap1conf10](https://user-images.githubusercontent.com/56616347/94952671-ba3f3780-04bc-11eb-8bb6-3f1234591c53.png)

> Fonte: O Autor}


## Access Point 2 adaptado - Notebook Series 5 Ultra

Nome: Access Point 2 - 5ultra.

Na configuração deste dispositivo, também não foi utilizado o zabbix-agent, sendo apenas o protocolo snmp o vetor de comunicação entre o dispositvo e o servidor zabbix assim como ocorre entre um access point comum.

Para isso foram necessários seguir alguns procedimentos listados abaixo:

1. Para alterar a configuração de rede deve-se digitar na barra de pesquisa do windows “ncpa.cpl” (sem aspas) e dar enter, em seguida dar duplo clique em [Ethernet], selecionar o item Protocolo IP Versão 4 (TCP/IPv4)  e clicar em [Propriedades]. Deve-se preencher com os dados conforme a \autoref{fig:ap2conf1}.

> Configuração Windows - Rede - passo 1

> ![ap2conf1](https://user-images.githubusercontent.com/56616347/94956395-764f3100-04c2-11eb-98db-08c03e744748.png)

> Fonte: O Autor

2. Digitar na barra de pesquisa do windows “optionalfeatures” e apertar [Enter] no teclado. Procurar o item “Protocolo SNMP” e ativar Provedor de SNMP WMI (que se trata de especificações para consolidação do gerenciamento de dispositivos e aplicações).

> Configuração Windows - Ativação SNMP - passo 2

> ![ap2conf2](https://user-images.githubusercontent.com/56616347/94956386-74856d80-04c2-11eb-8510-009e0f6d4bbd.png)

> Fonte: O Autor

A partir da atualização 1809 do windows 10, o SNMP, por ser o protocolo opcional do windows 10 pode estar ausente, não aparecendo conforme a imagem anterior. Se este for o caso deve-se instalá-lo primeiro. Abrindo o PowerShell e digitando os seguintes comandos:

#a) Para verificar a ausência do pacote:

    Get-WindowsCapability -Online -Name “SNMP *”  

#b) Para adicionar o pacote SNMP cliente:

    Add-WindowsCapability -Online -Name “SNMP.Client ~~~~ 0.0.1.0”

#c) Para verificar, em seguida, a disponibilidade do pacote:

    Get-WindowsCapability -Online -Name “SNMP *”

3. Em seguida, deve-se digitar na barra de pesquisas do windows “services.msc” e apertar enter. Seleciona-se o serviço SNMP, clica com o botão direito e em [Propriedades].

> Configuração Windows - SNMP - passo 3

> ![ap2conf3](https://user-images.githubusercontent.com/56616347/94956385-73ecd700-04c2-11eb-920f-10fa8c4e8c81.png)

> Fonte: O Autor

4. Na aba Agente, preenche-se a informação de contato e local do dispositivo e além disso marca-se todos os serviços que serão informados ao servidor de monitoramento.

> Configuração Windows - SNMP - passo 4

> ![ap2conf4](https://user-images.githubusercontent.com/56616347/94956382-73544080-04c2-11eb-9b4b-59bb61565303.png)

> Fonte: O Autor

5. Por fim, na aba Segurança, _adiciona-se uma comunidade somente leitura_ com o nome zabbix-joel. Coloca-se o ip do dispositivo que aceitará pacotes SNMP.

> Configuração Windows - SNMP - passo 5

> ![ap2conf5](https://user-images.githubusercontent.com/56616347/94956380-72bbaa00-04c2-11eb-8161-05800923714f.png)

> Fonte: O Autor


6. Para liberar pacotes ICMP vindos do servidor de monitoramento, assim como de outros dispositivos, deve-se criar uma regra no firewall do windows. Para isso deve-se digitar na barra de pesquisa do windows “Firewall do Windows com Segurança Avançada” e apertar enter.

> Configuração Windows - ICMP - passo 6

> ![ap2conf6](https://user-images.githubusercontent.com/56616347/94956377-72bbaa00-04c2-11eb-9c93-bb5086a7164c.png)

> Fonte: O Autor

7. Clicar em Regras de Entrada > Nova Regra… Na aba lateral [Protocolo e Portas] marcar a opção Tipo de protocolo: ICMPv4, depois clicar em [Avançar]

> Configuração Windows - ICMP - passo 7

> ![ap2conf7](https://user-images.githubusercontent.com/56616347/94956374-72231380-04c2-11eb-9a62-c3a205d5ee94.png)

> Fonte: O Autor

8. As próximas janelas basta deixar a configuração padrão e avançar até concluir o processo conforme as figuras dos passos 8, 9, 10 e 11.

> Configuração Windows - ICMP - passo 8

> ![ap2conf8](https://user-images.githubusercontent.com/56616347/94956373-718a7d00-04c2-11eb-8d5f-f4bf501e8577.png)

> Fonte: O Autor

> Configuração Windows - ICMP - passo 9

> ![ap2conf9](https://user-images.githubusercontent.com/56616347/94956371-70f1e680-04c2-11eb-92c1-0730802edf9f.png)

> Fonte: O Autor

> Configuração Windows - ICMP - passo 10

> ![ap2conf10](https://user-images.githubusercontent.com/56616347/94956392-75b69a80-04c2-11eb-83df-0855f2776699.png)

> Fonte: O Autor

> Configuração Windows - ICMP - passo 11

> ![ap2conf11](https://user-images.githubusercontent.com/56616347/94956391-75b69a80-04c2-11eb-8b9f-9671091d9a8d.png)

> Fonte: O Autor

Assim como foi feito no access point 1 adaptado, neste momento é transformado o notebook com o sistema operacional windows 10 em um access point, chamado pelo windows por Hotspot móvel. Para isso é necessário realizar todas as atualizações do windows update. Em seguida realize-se o seguinte procedimento conforme tutorial da microsoft (https://support.microsoft.com/pt-br/help/4027762/windows-use-your-pc-as-a-mobile-hotspot).

Selecionou-se o botão **Iniciar e Configurações > Rede e Internet > Hotspot móvel**.

Em **Compartilhar minha conexão de** Internet de, escolhe-se **Ethernet**.

Em **Compartilhar minha conexão por**, escolhe-se **Wi-fi**.

Selecionar **Editar** > inseriu-se o nome da rede e senha > **Salvar**.

Por fim é necessário ativar **Compartilhar minha conexão de Internet com outros dispositivos**.

> Habilitação do Access Point 2 (5Ultra)

> ![ap2conf12](https://user-images.githubusercontent.com/56616347/94956390-751e0400-04c2-11eb-8c4d-c66bd18ef1e3.png)

> Fonte: O Autor

Para configurar o novo host no servidor zabbix basta realizar procedimento semelhante aos descritos no access-point 1 alterando apenas os nomes dos dispositivos.