# Configurando um Hub a partir de um Roteador Comum

Para o switch de rede foi realizada uma adaptação no roteador multilaser modelo RE027, firmaware: 3.11.2 Build 110527 Rel.39269n, para usá-lo como switch-hub, ou seja, que trabalha na camada 2 de abstração de dados, apenas distribuindo os pacotes, conforme será citado a seguir:

* WPS desativado;
* Operation mode: AP Router;
* Network: 192.168.1.1;
* Masc: 255.255.255.0;
* Wireless:
  * Disable wireless router radio;
  * Disable SSID broadcast;
  * Disable WDS.
* DHCP disable;
* Security:
  * Firewall SPI: Disable.

Uma importante observação é que foi desconectado a antena wireless e usadas apenas as portas LAN1, LAN2, LAN3 e LAN4. A porta WAN foi isolada, pois não é utilizada.

Uma vez configurado este roteador como switch-hub suas configurações se tornam inacessíveis via ip, sendo necessário resetá-lo se quiser realizar modificações. Deste modo, apesar de ser apresentado um ip que foi configurado ele não influencia no projeto em si.

> Dispositivo Utilizado

> ![hub](https://user-images.githubusercontent.com/56616347/95026445-c74c5a00-0667-11eb-90a8-c54d805deffb.jpeg)

> Fonte: O Autor