# Configuração de Notificações via E-mail

Uma importante funcionalidade do servidor Zabbix é a possibilidade de configurar notificações automáticas. Deste modo, buscou-se um método que dependesse do mínimo de recursos possíveis, possibilitanto o acesso à maioria dos administradores de sistemas. 

No passo a passo a seguir é apresentado a configuração de notificações via e-mail diretamente do servidor, usando para isso o programa ssmtp, do qual utilizou o tutorial disponível em https://wiki.debian.org/sSMTP.  . Enquanto isso, o parte de configuração do zabbix foi extraído do manual do zabbix 3.0.

Primeiramente é necessário ter um e-mail em mãos para iniciar o procedimento, neste caso foi utilizado o \emph{e-mail} joel.unifesp@gmail.com.

Abrindo um terminal linux deve-se executar os seguintes procedimentos:

#1. Instalando o pacote ssmtp:

     apt-get install ssmtp

#2. Utilizando um editor de texto, editar o arqvuio ssmtp.conf:

     nano /etc/ssmtp/ssmtp.conf

     root=joel.unifesp@gmail.com     #Nome da conta de e-mail
     mailhub=smtp.gmail.com:465      #Servidor de envio de e-mail e porta padrao
     FromLineOverride=YES            #Definir o proprio endereco de dominio?
     AuthUser=joel.unifesp@gmail.com #Conta de e-mail propriamente dita
     AuthPass=Colocar_a_senha        #Senha da conta de e-mail 
     UseTLS=YES                      #Habilitar a utilizacao do protocolo de seguranca TLS

Em seguida é realizada a configuração no Zabbix:

1. No painel do Zabbix acessar [Administração] -> [Tipos de Mídias]:

> Configuração SSMTP - Passo 1

> ![ssmtp1](https://user-images.githubusercontent.com/56616347/94951684-202abf80-04bb-11eb-8856-297cb98f900b.png)

> Fonte: O Autor


2. Clicar no link [Email] e preencher as informações conforme a imagem abaixo:

> Configuração SSMTP - Passo 2

> ![ssmtp2](https://user-images.githubusercontent.com/56616347/94951680-1f922900-04bb-11eb-896b-d6d4c079fb56.png)

> Fonte: O Autor

3. Por fim basta clicar no campo atualizar e estará configurado.



