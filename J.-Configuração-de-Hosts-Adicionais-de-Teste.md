# Configuração de Hosts Adicionais de Teste

Com o objetivo de realizar testes de rede, faz-se necessário a configuração de alguns hosts adicionais. Esses hosts permitem, por exemplo, verificar se a conexão com a internet está ativa.

Será apresentada a configuração de dois hosts de teste usando o site e dns Google respectivamente, seguindo os procedimentos abaixo.

1. No menu do zabbix, clicar em [Configuração] > [Hosts] > [Criar Host]

> Criação de Novo Host 1 - Passo 1

> ![hosts1](https://user-images.githubusercontent.com/56616347/95036771-51fc7b80-069f-11eb-8192-f53c77fd81b4.png)

> Fonte: O Autor

2. Na tela que irá abrir deve-se preencher as seguintes informações:

Na aba [Host]:

* Nome do Host: Internet
* Nome visível: Conexão com a internet 1
* Grupos: Discovered Host (pode-se criar um novo grupo se preferir)
* Inteface do Agente: 
  * Endereço IP: 172.217.29.238
  * Nome DNS: google.com
  * Contectado a: IP
  * Porta 10500

> Criação de Novo Host 1 - Passo 2

> ![hosts2](https://user-images.githubusercontent.com/56616347/95036968-dea73980-069f-11eb-879f-3a6cf3e53448.png)

> Fonte: O Autor

3. Na aba [Templates] deve-se, na caixa [Associado aos Templates] clicar em [Selecionar] e escolher [Template Module ICMP Ping].

> Criação de Novo Host 1 - Passo 3

> ![hosts3](https://user-images.githubusercontent.com/56616347/95036770-5163e500-069f-11eb-8873-77f19773c0fc.png)

> Fonte: O Autor

4. Os demais itens deve ser mantido como padrão, clicar o botão [Atualizar] e estará pronta a configuração.

Agora é apresentado passos semelhantes, entretanto, para configurar mais um host de teste que será o DNS Google.

5. No menu do zabbix, clicar em [Configuração] > [Hosts] > [Criar Host]

> Criação de Novo Host 2 - Passo 5

> ![hosts1](https://user-images.githubusercontent.com/56616347/95036771-51fc7b80-069f-11eb-8192-f53c77fd81b4.png)

> Fonte: O Autor

6. Na tela que irá abrir deve-se preencher as seguintes informações:

Na aba [Host]:

* Nome do Host: Internet 2
* Nome visível: Conexão com a internet 2
* Grupos: Discovered Host (pode-se criar um novo grupo se preferir)
* Inteface do Agente: 
  * Endereço IP: 8.8.8.8
  * Nome DNS: google.com
  * Contectado a: DNS
  * Porta 10500

> Criação de Novo Host 2 - Passo 6

> ![hosts4](https://user-images.githubusercontent.com/56616347/95036768-50cb4e80-069f-11eb-929d-69afae13d2cc.png)

> Fonte: O Autor

7. Na aba [Templates] deve-se, na caixa [Associado aos Templates] clicar em [Selecionar] e escolher [Template Module ICMP Ping].

> Criação de Novo Host 2 - Passo 7

> ![hosts5](https://user-images.githubusercontent.com/56616347/95036767-5032b800-069f-11eb-96ae-f16db1ea493a.png)

> Fonte: O Autor

8. Os demais itens deve ser mantido como padrão, clicar o botão [Atualizar] e estará pronta a configuração.