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

\begin{figure}[H]
\centering 
\caption{Configuração novo \emph{Host} Zabbix passo 5 – Dispositivo configurado}
\label{fig:ap1conf8}
\includegraphics[scale=0.4]{imagens/ap1conf8.png}
\legend{Fonte: O Autor}
\end{figure}

6. Dentro de 1 hora é possível verificar os dados sendo recebidos pelo servidor. Basta acessar [Monitoramento] > [Gráficos]. E selecionar as seguintes opções:

\begin{itemize}
    \item Grupo: \emph{Access Points}
    \item Host: \emph{Access Point} 1 – S400
    \item Gráfico: Interface enp1s0(): \emph{Network trafic} (exemplo de interface de rede cabeada, verificando o tráfego de rede).
    \item \emph{Zoom}: Ultima 1 hora
\end{itemize}

\begin{figure}[H]
\centering 
\caption{Configuração novo \emph{Host} Zabbix passo 6 – Visualização de dados no gráfico}
\label{fig:ap1conf9}
\includegraphics[scale=0.35]{imagens/ap1conf9.png}
\legend{Fonte: O Autor}
\end{figure}

A fim de simular corretamente o access point, foi utilizado o recurso no sistema operacional Linux Mint que permite torná-lo um access point, transmitindo sua conexão da rede cabeada (interface enp1s0: Interface Realtek Semiconductor Co., Ltd. RTL810xE PCI Express Fast Ethernet controller) para a rede wirelless (interface wlp2s0: Interface Qualcomm Atheros AR9285 Wireless Network Adapter (PCI-Express)), assim como faz o access point em si.

\begin{figure}[H]
\centering 
\caption{Habilitação do \emph{Access Point} 1 (S400)}
\label{fig:ap1conf10}
\includegraphics[scale=0.4]{imagens/ap1conf10.png}
\legend{Fonte: O Autor}
\end{figure}

\subsection{\emph{Access Point} 2 adaptado - \emph{Notebook Series 5 Ultra}}
\label{sec:estrutura-ap2}

Nome: Access Point 2 - 5ultra.

Na configuração deste dispositivo, também não foi utilizado o zabbix-agent, sendo apenas o protocolo snmp o vetor de comunicação entre o dispositvo e o servidor zabbix assim como ocorre entre um \emph{access point} comum.

Para isso foram necessários seguir alguns procedimentos listados abaixo:

1. Para alterar a configuração de rede deve-se digitar na barra de pesquisa do windows “ncpa.cpl” (sem aspas) e dar enter, em seguida dar duplo clique em [Ethernet], selecionar o item Protocolo IP Versão 4 (TCP/IPv4)  e clicar em [Propriedades]. Deve-se preencher com os dados conforme a \autoref{fig:ap2conf1}.

\begin{figure}[H]
\centering 
\caption{Configuração Windows - Rede - passo 1}
\label{fig:ap2conf1}
\includegraphics[scale=0.7]{imagens/ap2conf1.png}
\legend{Fonte: O Autor}
\end{figure}

2. Digitar na barra de pesquisa do windows “optionalfeatures” e apertar enter. Procurar o item “Protocolo SNMP” e ativar Provedor de SNMP WMI (que se trata de especificações para consolidação do gerenciamento de dispositivos e aplicações).

\begin{figure}[H]
\centering 
\caption{Configuração Windows - Ativação SNMP - passo 2}
\label{fig:ap2conf2}
\includegraphics[scale=0.7]{imagens/ap2conf2.png}
\legend{Fonte: O Autor}
\end{figure}

A partir da atualização 1809 do windows 10, o SNMP, por ser o protocolo opcional do windows 10 pode estar ausente, não aparecendo conforme a \autoref{fig:ap2conf2}. Se este for o caso deve-se instalá-lo primeiro. Abrindo o \emph{PowerShell} e digitando os seguintes comandos:

\label{code:ap2-configuracao.v}
\lstinputlisting{Codigos/ap2-configuracao.v}

3. Em seguida, deve-se digitar na barra de pesquisas do windows “services.msc” e apertar enter. Seleciona-se o serviço SNMP, clica com o botão direito e em [Propriedades].

\begin{figure}[H]
\centering 
\caption{Configuração Windows - SNMP - passo 3}
\label{fig:ap2conf3}
\includegraphics[scale=0.6]{imagens/ap2conf3.png}
\legend{Fonte: O Autor}
\end{figure}

4. Na aba Agente, preenche-se a informação de contato e local do dispositivo e além disso marca-se todos os serviços que serão informados ao servidor de monitoramento.

\begin{figure}[H]
\centering 
\caption{Configuração Windows - SNMP - passo 4}
\label{fig:ap2conf4}
\includegraphics[scale=0.7]{imagens/ap2conf4.png}
\legend{Fonte: O Autor}
\end{figure}

5. Por fim, na aba Segurança, \underline{adiciona-se uma comunidade somente leitura} com o nome zabbix-joel. Coloca-se o ip do dispositivo que aceitará pacotes SNMP.

\begin{figure}[H]
\centering 
\caption{Configuração Windows - SNMP - passo 5}
\label{fig:ap2conf5}
\includegraphics[scale=0.7]{imagens/ap2conf5.png}
\legend{Fonte: O Autor}
\end{figure}

6. Para liberar pacotes ICMP vindos do servidor de monitoramento, assim como de outros dispositivos, deve-se criar uma regra no firewall do windows. Para isso deve-se digitar na barra de pesquisa do windows “Firewall do Windows com Segurança Avançada” e apertar enter.

\begin{figure}[H]
\centering 
\caption{Configuração Windows - ICMP - passo 6}
\label{fig:ap2conf6}
\includegraphics[scale=0.7]{imagens/ap2conf6.png}
\legend{Fonte: O Autor}
\end{figure}

7. Clicar em Regras de Entrada > Nova Regra… Na aba lateral [Protocolo e Portas] marcar a opção Tipo de protocolo: ICMPv4, depois clicar em [Avançar]

\begin{figure}[H]
\centering 
\caption{Configuração Windows - ICMP - passo 7}
\label{fig:ap2conf7}
\includegraphics[scale=0.7]{imagens/ap2conf7.png}
\legend{Fonte: O Autor}
\end{figure}

8. As próximas janelas basta deixar a configuração padrão e avançar até concluir o processo conforme as figuras \ref{fig:ap2conf8}, \ref{fig:ap2conf9}, \ref{fig:ap2conf10} e \ref{fig:ap2conf11}.

\begin{figure}[H]
\centering 
\caption{Configuração Windows - ICMP - passo 8}
\label{fig:ap2conf8}
\includegraphics[scale=0.7]{imagens/ap2conf8.png}
\legend{Fonte: O Autor}
\end{figure}

\begin{figure}[H]
\centering 
\caption{Configuração Windows - ICMP - passo 9}
\label{fig:ap2conf9}
\includegraphics[scale=0.7]{imagens/ap2conf9.png}
\legend{Fonte: O Autor}
\end{figure}

\begin{figure}[H]
\centering 
\caption{Configuração Windows - ICMP - passo 10}
\label{fig:ap2conf10}
\includegraphics[scale=0.7]{imagens/ap2conf10.png}
\legend{Fonte: O Autor}
\end{figure}

\begin{figure}[H]
\centering 
\caption{Configuração Windows - ICMP - passo 11}
\label{fig:ap2conf11}
\includegraphics[scale=0.7]{imagens/ap2conf11.png}
\legend{Fonte: O Autor}
\end{figure}

Assim como foi feito no access point 1 adaptado, neste momento é transformado o notebook com o sistema operacional windows 10 em um access point, chamado pelo windows por Hotspot móvel. Para isso é necessário realizar todas as atualizações do windows update. Em seguida realize-se o seguinte procedimento conforme tutorial da microsoft \cite{windows:manual}.

Selecionou-se o botão \textbf{Iniciar e Configurações > Rede e Internet > Hotspot móvel}.

Em \textbf{Compartilhar minha conexão de} Internet de, escolhe-se \textbf{Ethernet}.

Em \textbf{Compartilhar minha conexão por}, escolhe-se \textbf{Wi-fi}.

Selecionar \textbf{Editar} > inseriu-se o nome da rede e senha > \textbf{Salvar}.

Por fim é necessário ativar \textbf{Compartilhar minha conexão de Internet com outros dispositivos}.

\begin{figure}[H]
\centering 
\caption{Habilitação do \emph{Access Point} 2 (5Ultra)}
\label{fig:ap2conf12}
\includegraphics[scale=0.7]{imagens/ap2conf12.png}
\legend{Fonte: O Autor}
\end{figure}

Para configurar o novo \emph{host} no servidor zabbix basta realizar procedimento semelhante aos descritos da \autoref{fig:ap1conf4} à \autoref{fig:ap1conf9} alterando apenas os nomes dos dispositivos.