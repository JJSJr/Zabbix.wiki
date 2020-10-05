# Configurando um Repetidor a partir de um Roteador Comum

A fim de simular um modem que transmitisse o link de internet, foi configurado o roteador Tp-link modelo TL-WR720N como repetidor. Esta metodologia foi aplicada a fim de facilitar o processo de configuração do laboratório, que não dispunha de conexão cabeada, estendendo, desse modo, o sinal e dando a possibilidade de determinar uma faixa de rede a ser utilizada para os dispositivos do projeto.

Conforme definido no "0 Resumo e Condições Iniciais", foi definido o IP 192.168.0.2 para o roteador, como apresentado na imagem abaixo.

> Configuração do modem passo 1 - Configuração do endereço IP do roteador (que simula o modem)

> ![repetidor1](https://user-images.githubusercontent.com/56616347/95020115-95bf9880-063f-11eb-8fa8-07179b44f2c8.png)

> Fonte: O Autor

Em seguida, foi realizada a configuração do nome do roteador, em SSID1, o canal e modo, que devem ser iguais o do roteador principal. Além disso, é habilitado o WDS (Wireless Distribution System) que tem a função permitir que diversos roteadores sem fio usem a mesma conexão internet.

> Configuração do modem passo 2

> ![repetidor2](https://user-images.githubusercontent.com/56616347/95020116-96f0c580-063f-11eb-9358-8f026d59ed98.png)

> Fonte: O Autor

É necessário também configurar o nome, mac address e senha do roteador principal, conforme apresentado abaixo.

> Configuração do modem passo 3

> ![repetidor3](https://user-images.githubusercontent.com/56616347/95020118-97895c00-063f-11eb-9969-9830da81f166.png)

> Fonte: O Autor

Por fim, foi habilitado no DHCP do roteador, a faixa de IP que seria utilizada para os dispositivos do projeto, iniciando-se no 192.168.0.10 e finalizando em 192.168.0.99. 

> Configuração do modem passo 4 - Faixa de IP

> ![repetidor4](https://user-images.githubusercontent.com/56616347/95020120-98ba8900-063f-11eb-9396-1322e5442eb1.png)

> Fonte: O Autor

A seguinte observação se faz necessária: No roteador principal, o qual verdadeiramente possui o link de internet, foi configurado a faixa de distribuição de ip 192.168.0.100 até  192.168.0.254, para que não ocorressem conflitos entre dispositivos conectados a rede que não pertencessem ao projeto. 

A faixa de ip para distribuição do dhcp do repetidor está entre 192.168.0.10 até 192.168.0.99, sendo que foram cadastrados os macs do servidor zabbix e access points para obterem sempre os mesmo endereços ips, conforme a imagem abaixo. Isso se faz necessário para o momento da configuração dos dispositivos no servidor zabbix, além de ser o modo utilizado em grandes redes, cuja diferença está na utilização de um servidor dhcp dedicado.

> Configuração do modem passo 5 - Mac Address x Endereços

> ![repetidor6](https://user-images.githubusercontent.com/56616347/95020122-99ebb600-063f-11eb-8a30-36733bb7886e.png)

> Fonte: O Autor

Outra observação importante é que este roteador não faz parte dos access points utilizados para monitoramento por dois motivos: 1. Não possui o protocolo snmp e 2. É utilizado exclusivamente com o intuito de oferecer a internet aos demais dispositivos.

Abaixo é apresentada uma imagem do dispositivo utilizado.

> Dispositivo Utilizado

> ![repetidor7](https://user-images.githubusercontent.com/56616347/95026447-c7e4f080-0667-11eb-8023-5edc61c7ff08.jpeg)

> Fonte: O Autor