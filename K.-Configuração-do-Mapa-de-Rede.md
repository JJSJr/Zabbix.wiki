# Configuração do Mapa de Rede

Para configurar um mapa, deve-se seguir os seguintes passos:

1. No painel de configuração clicar nos links [Monitoramento] > [Mapas] > [Criar Mapa] conforme a imagem abaixo:

> Configuração do Mapa - Passo 1

> ![mapa1](https://user-images.githubusercontent.com/56616347/95029218-fde09f80-067c-11eb-8719-c5c05ef34e97.png)

> Fonte: Autor

2. Em seguida, atribuir um nome para o mapa (Rede de Monitoramento) e demais as configurações padrão e clicar em [Adicionar].

> Configuração do Mapa - Passo 2

> ![mapa2](https://user-images.githubusercontent.com/56616347/95029216-fd480900-067c-11eb-9a9a-64b22ce93de7.png)

> Fonte: Autor

3. Clicar no novo mapa criado "Rede de Monitoramento" que aparecerá na tela seguinte:

> Configuração do Mapa - Passo 3

> ![mapa3](https://user-images.githubusercontent.com/56616347/95029215-fcaf7280-067c-11eb-89a6-fef9b0b86d9d.png)

> Fonte: Autor

4. Na nova tela, clicar em [Editar Mapa]:

> Configuração do Mapa - Passo 4

> ![mapa4](https://user-images.githubusercontent.com/56616347/95029213-fcaf7280-067c-11eb-8684-6eaf1b24d845.png)

> Fonte: Autor

5. Na tela seguinte, deve-se clicar em novo e adicionar os 7 novos elementos que são utilizados nesse projeto.

> Configuração do Mapa - Passo 5

> ![mapa5](https://user-images.githubusercontent.com/56616347/95029212-fc16dc00-067c-11eb-8f78-5ed157956c23.png)

> Fonte: Autor

6. Em seguida, deve-se clicar no novo elemento e realizar as seguintes modificações:

* Tipo: Host
* Nome: {HOST.NAME}
* Host: Zabbix server
* Ícone Padrão: Zabbix-server-3D-(128)
    
Por fim basta clicar em aplicar e verificar a mudança do ícone.

> Configuração do Mapa - Passo 6

> ![mapa6](https://user-images.githubusercontent.com/56616347/95029211-fb7e4580-067c-11eb-8073-372b4b2453fc.png)

> Fonte: Autor

7. Clicar em um novo elemento e colocar as seguintes características:

* Tipo: Host
* Nome: SWITCH
* Host: Conexão com a internet 1 (conforme \autoref{sec:hosts-teste}
* Ícone Padrão: Hub-(96)

> Configuração do Mapa - Passo 7

> ![mapa7](https://user-images.githubusercontent.com/56616347/95029210-fae5af00-067c-11eb-804d-1a763f3d9b14.png)

> Fonte: Autor

8. Aplicando o item anterior, ir para o próximo e colocar as seguintes características:

* Tipo: Host
* Nome: INTERNET / DHCP
* Host: Conexão com a internet 2 (conforme \autoref{sec:hosts-teste}
* Ícone Padrão: Modem-(96)

> Configuração do Mapa - Passo 8

> ![mapa8](https://user-images.githubusercontent.com/56616347/95029208-f9b48200-067c-11eb-8853-7ecfd8153ded.png)

> Fonte: Autor

9. Aplicando o item anterior, ir para o próximo e colocar as seguintes características:

* Tipo: Host
* Nome: {HOST.NAME} {HOST.IP}
* Host: Access Point 1 - S400
* Ícone Padrão: Router-Symbol-(64)

> Configuração do Mapa - Passo 9

> ![mapa9](https://user-images.githubusercontent.com/56616347/95029209-fa4d1880-067c-11eb-9d92-905c34ba9e40.png)

> Fonte: Autor}

10. Aplicando o item anterior, ir para o próximo e colocar as seguintes características:

* Tipo: Host
* Nome: {HOST.NAME} {HOST.IP}
* Host: Access Point 1 - 5Ultra
* Ícone Padrão: Router-Symbol-(64)

> Configuração do Mapa - Passo 10

> ![mapa10](https://user-images.githubusercontent.com/56616347/95029207-f91beb80-067c-11eb-82a3-255561867939.png)

> Fonte: Autor

11. Aplicando o item anterior, ir para o próximo e colocar as seguintes características:

* Tipo: Host
* Nome: WI-FI 1
* Host: Conexão com a Internet 1
* Ícone Padrão: Cloud-(96)

> Configuração do Mapa - Passo 11

> ![mapa11](https://user-images.githubusercontent.com/56616347/95029205-f8835500-067c-11eb-9ad0-131d31bcd2db.png)

> Fonte: Autor

12. Aplicando o item anterior, ir para o próximo e colocar as seguintes características:

* Tipo: Host
* Nome: WI-FI 2
* Host: Conexão com a Internet 1
* Ícone Padrão: Cloud-(96)

> Configuração do Mapa - Passo 12

> ![mapa12](https://user-images.githubusercontent.com/56616347/95029204-f7eabe80-067c-11eb-983b-1c0cf3d4de4b.png)

> Fonte: Autor

13. Por fim é necessário realizar as conexões entre os dispositivos. Para isso é necessário selecionar os dois dispositivos a serem conectados e no menu dos mapas clicar em [Novo] > [Link]. Para este caso está sendo selecionado WIFI 1 e Acess Point 1 - S400. 

> Configuração do Mapa - Passo 13

> ![mapa13](https://user-images.githubusercontent.com/56616347/95029202-f7eabe80-067c-11eb-9866-f1705125d354.png)

> Fonte: Autor

14. Na caixa do link, deve-se clicar em [Editar], em seguida, na caixa indicadores de links deve-se clicar em [Adicionar]. Deve-se adicionar as métricas conforme a imagem abaixo.

> Configuração do Mapa - Passo 14

> ![mapa14](https://user-images.githubusercontent.com/56616347/95029201-f7522800-067c-11eb-8d92-8d6f0df595ad.png)

> Fonte: Autor

Como os nomes das métricas sugerem, elas são testes de conexão que são realizados entre os dispositivos que foram criados os links. Neste caso foi criado o pacotes de ping perdidos com o access-point 1 que será colorida a linha com vermelho quando acontecer, falta de conexão ICMP com o access-point 1 1 que será colorido com rosa e falta de conexão ICMP com a internet 1 que será colorido com laranja.

15. Realizando procedimento semelhante ao anterior, seleciona-se agora WIFI 2 e access-point 2 - 5Ultra.

> Configuração do Mapa - Passo 15

> ![mapa15](https://user-images.githubusercontent.com/56616347/95029200-f6b99180-067c-11eb-8134-0fa04e2d2322.png)

> Fonte: Autor

16. Link entre Acess Point 2 - 5Ultra e Switch.

> Configuração do Mapa - Passo 16

> ![mapa16](https://user-images.githubusercontent.com/56616347/95029198-f620fb00-067c-11eb-92bc-9716b345508d.png)

> Fonte: Autor

17. Link entre Acess Point 1 - S400 e Switch.

> Configuração do Mapa - Passo 17

> ![mapa17](https://user-images.githubusercontent.com/56616347/95029197-f620fb00-067c-11eb-80f5-d25c57c84876.png)

> Fonte: Autor

18. Link entre Switch e Zabbix Server.

> Configuração do Mapa - Passo 18

> ![mapa18](https://user-images.githubusercontent.com/56616347/95029196-f5886480-067c-11eb-8869-ee3c181883aa.png)

> Fonte: Autor

19. Link entre Switch e Internet / DHCP.

> Configuração do Mapa - Passo 19

> ![mapa19](https://user-images.githubusercontent.com/56616347/95029194-f4efce00-067c-11eb-9d42-e4776d58855c.png)

> Fonte: Autor