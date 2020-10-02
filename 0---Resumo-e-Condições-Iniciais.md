# Estrutura de Rede e Link de Internet

Em uma estrutura de rede convencional, uma organização recebe um link de internet vindo de alguma concessionária governamental ou privada, geralmente através de fibra ótica. Esse link, que normalmente é acima de 1 Giga Byte, após passar pelos servidores necessários (a fim de disponibilizar serviços aos usuários), é distribuído para todos os hosts da referida organização.

Para simular esse cenário, foi utilizado um roteador com ip fixo, previamente configurado na “rede provedora” para iniciar o processo. A imagem abaixo ilustra o modelo da rede, na qual o rack contém todos os equipamentos de hardware e este se liga, através de cabo, aos access points distribuídos em determinada região geográfica.

> Modelo da Implementação
![esquema](https://user-images.githubusercontent.com/56616347/94193225-76c64700-fe86-11ea-8e1e-0b9c777c014b.jpg)
> Fonte: O autor (utilizando software Skectchup)

A estrutura de rede foi escolhida de acordo com a necessidade do serviço de monitoramento Zabbix. Para este monitoramento o servidor se encontra na mesma faixa de rede dos access points que irão distribuir a internet, o que torna mais ágil o recebimento dos dados, pois não possui nenhum dispositivo no caminho, a não ser o próprio switch-hub.

Foi utilizada para este projeto a rede 192.168.0.0/24, sendo o gateway 192.168.0.1, máscara 255.255.255.0 e broadcast 192.168.0.255. Dentro desta faixa foram configurados os seguintes ips fixos, listados na tabela abaixo:

| HOST | IP |
| ------------------- | ------------------- |
| MODEM INTERNET | 192.168.0.2 |
| SWITCH-HUB | Não possui endereço IP |
| ZABBIX-SERVER |  192.168.0.10 |
| ACCESS-POINT 1 | 192.168.0.11 |
| ACCESS-POINT 2 | 192.168.0.12 |