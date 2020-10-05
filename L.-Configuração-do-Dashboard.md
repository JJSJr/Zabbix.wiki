# Configuração do Dashboard

Para criar um Dashboard personalizado, deve-se seguir os passos a seguir:

1. No menu Zabbix clicar em [Monitoramento] > [Dashboard] > [Criar dashboard]

> Configuração do Dashboard - Passo 1

> ![dash1](https://user-images.githubusercontent.com/56616347/95039302-c1299e00-06a6-11eb-96d0-a55277106c71.png)

> Fonte: O Autor

2. Atribuir um nome ao Dashboard:

> Configuração do Dashboard - Passo 2

> ![dash2](https://user-images.githubusercontent.com/56616347/95039301-c1299e00-06a6-11eb-8fcc-45cd5c43430a.png)

> Fonte: O Autor

3. Na tela seguinte deve-se clicar na tela para adicionar um novo widget e preenche-lo com as seguintes informações:

* Tipo: Gráfico
* Nome: Link de Internet
* Intervalo de Atualização: 30 segundos
* Conjunto de Dados: Selecionar Conexão com a internet 2
* Conjunto de Dados: ICMP ping

Os demais itens pode-se manter o padrão, sendo as cores, desenho da barra e demais características do gráfico, passível de ser alterados de acordo com o usuário.

> Configuração do Dashboard - Passo 3

> ![dash3](https://user-images.githubusercontent.com/56616347/95039298-c0910780-06a6-11eb-9c59-22155a282eda.png)

> Fonte: O Autor

Este procedimento foi realizado para criar os gráficos Link de Internet, Access Point 1 - S400 - Conectividade e Access Point 2 - 5Ultra - Conectividade, alterando-se apenas o item [Conjunto de Dados] para os valores correspondentes a cada dispositivo.

4. Para criar um novo item personalizado para captar os dados enviar e recebidos da placa wireless dos access point, deve-se criar um novo item e configurar com os seguintes dados:

* Tipo: Gráfico
* Nome: Access Point 1 - S400 - Pct recebidos (escuro) e enviados (claro) wireless
* Intervalo de Atualização: 1 minuto
* Conjunto de Dados: Access Point 1 - S400
* Conjunto de Dados: Interface wlp2s0(): Bits received e Interface wlp2s0(): Bits sent

O nome da placa wireless corresponde à placa do access point utilizado para o access point 1, deste modo, para cada dispositivo esse nome irá variar. Os demais item personalizáveis como cores etc podem ser modificados.

> Configuração do Dashboard - Passo 4

> ![dash4](https://user-images.githubusercontent.com/56616347/95039297-bff87100-06a6-11eb-85ad-98d5688fa591.png)

> Fonte: O Autor

Para adicionar o gráfico correspondente ao access point 2, basta alterar o [Nome] para "Access Point 2 - Pct recebidos e enviados" o [Conjunto de Dados] para Access Point 2 - 5Ultra e a placa wireless correspondente a ele, o qual neste caso é: Interface wireless-0(Wi-Fi-WFP Native MAC Layer LightWeight Filter-0000): Bits received e Interface wireless-0(Wi-Fi-WFP Native MAC Layer LightWeight Filter-0000): Bits sent.

5. Para adicionar mais um gráfico personalizado com os dados de processamento basta criar um novo item com as seguintes configurações:

* Tipo: Gráfico
* Nome: Access Point 1 - S400 - Uso de Processamento
* Intervalo de Atualização: 1 minuto
* Conjunto de Dados: Access Point 1 - S400
* Conjunto de Dados: CPU Utilization

> Configuração do Dashboard - Passo 5

> ![dash5](https://user-images.githubusercontent.com/56616347/95039294-bf5fda80-06a6-11eb-990c-16a4a75943a0.png)

> Fonte: O Autor

Para criar um item semelhante para o segundo access point basta alterar o [Nome] para "Access Point 2 - Uso de Processamento" e o [Conjunto de Dados] para Access Point 2 - 5Ultra.

6. Pode-se criar um item para o mapa, em criar novo item e colocar as seguintes informações:

* Tipo: Mapa
* Nome: padrão
* Intervalo de Atualização: 30 segundos
* Tipo da Fonte: Mapa
* Mapa: Rede de Monitoramento

> Configuração do Dashboard - Passo 6

> ![dash6](https://user-images.githubusercontent.com/56616347/95039291-bec74400-06a6-11eb-8a69-3f0671862b27.png)

> Fonte: O Autor

7. Além disso, com a intenção de ajudar o administrador, podes-se criar um wigdet com um relógio, criando um novo item e colocando as seguintes configurações: 

* Tipo: Relógio
* Nome: padrão
* Intervalo de Atualização: (não faz diferença)
* Tipo de Horário: Hora local

> Configuração do Dashboard - Passo 7

> ![dash7](https://user-images.githubusercontent.com/56616347/95039289-be2ead80-06a6-11eb-8392-62cbdb21ec52.png)

> Fonte: O Autor