Na grande maioria das vezes você já terá criado um usuário durante o processo de instalação do linux em sua máquina, mas normalmente esse usuário não é criado com privilégios de administrador do sistema. 
Para facilitar um poucos as coisas, vamos configurar o usuário para que ele tenha privilégios administrativos e não precise digitar a senha de administrador sempre que for instalar um novo pacote.
Para isso, abra um terminal e digite o comando:

`sudo visudo`

O arquivo que acaba de ser aberto possui as configurações e permissões de usuários do sistema. Vamos, inicialmente, dar permissões administrativas ao usuário criado anteriormente. Para isso, vá até a linha que possui as seguintes informações:

> \# User privilege specification <br/>
> root    ALL=(ALL:ALL) ALL

Agora adicione a seguinte linha logo abaixo do trecho de código citado acima:

> nome_usuario ALL=(ALL:ALL) ALL

Isso irá dar permissões administrativas ao usuário.
Agora, vamos configurar para que não seja solicitada a senha sempre que este usuário fizer alguma ação administrativa, como instalar um novo pacote ou se conectar à uma VPN, por exemplo. Para isso, basta adicionar a seguinte linha no final do arquivo:

> nome_usuario ALL=(ALL) NOPASSWD: ALL

As últimas linhas do arquivo ficarão algo parecido com isso:

> \# includedir /etc/sudoers.d <br/>
> nome_usuario ALL=(ALL) NOPASSWD: ALL

E pronto! Seu usuário estará configurado como um administrador do sistema que não precisará de senha para cada comando digitado no terminal.

### [Próximo passo: Configurar o Android Studio](https://github.com/Monitora-Mobile-Training-Room/linux-guide/wiki/4\)-Configurar-Android-Studio)