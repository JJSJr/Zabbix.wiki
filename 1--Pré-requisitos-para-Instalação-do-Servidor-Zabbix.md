Os pré-requisitos para instalação do servidor Zabbix são descritos no manual (https://www.zabbix.com/documentation/current/pt/manual/installation/requirements), entretanto, a fim de facilitar, é apresentado um resumo dos itens necessários:

# **Pré-requisitos Físicos**

Segundo a documentação do Zabbix, para sua instalação são necessárias as seguintes configurações de Hardware da máquina:
* Memória RAM: Mínimo de 128 MB (pode ser necessário aumentar de acordo com a quantidade de hosts e parâmetros monitorados);
* Disco: Mínimo de 256 MB disponíveis (pode ser necessário aumentar de acordo com a quantidade de hosts e parâmetros monitorados);
* CPU: Quantidade relativa a quantidade de parâmetros monitorados e da \emph{engine} do SGBD. Em uma configuração mínima (que se aplica a este caso) com uma plataforma CentOS (ou similitar) com menos de 500 \emph{hosts} monitorados é necessário uma CPU de até 2 cores;
* Portas usbs para fins diversos.

Além disso, embora não citados na documentação são necessárias as seguintes características no que se refere ao Hardware da máquina:

* Conector fêmea RJ-45: Para conectar o servidor ao \emph{Switch} de rede;
* Conector fêmea de vídeo (HDMI, VGA ou outro): Caso queira exibir os gráficos em um segundo monitor, como é de costume para esse tipo de aplicação;


# ** Pré-requisitos Lógicos**

Os pré-requisitos lógicos iniciais são descritos no momento do download do Zabbix (https://www.zabbix.com/download). Para este procedimento foram usados as seguintes versões:

* Zabbix 4.4;
* Sistema Operacional: Ubuntu 18.04 (BIONIC);
* Servidor MySQL;
* Servidor Apache.

Nos pré-requisitos adicionais referenciam também:

* Servidor PHP.