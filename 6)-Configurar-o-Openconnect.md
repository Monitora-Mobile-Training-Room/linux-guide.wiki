O openconnect é um VPN client que serve como alternativa para que possamos nos conectar à uma Cisco AnyConnect VPN utilizando o terminal do Linux.

> OpenConnect is an SSL VPN client initially created to support Cisco's AnyConnect SSL VPN. It has since been ported to support the Juniper SSL VPN which is now known as Pulse Connect Secure.<br/>
> OpenConnect is released under the GNU Lesser Public License, version 2.1.<br/>
> Like vpnc, OpenConnect is not officially supported by, or associated in any way with, Cisco Systems, Juniper Networks or Pulse Secure. It just happens to interoperate with their equipment.<br/><br/>
> fonte: [http://www.infradead.org/openconnect/](http://www.infradead.org/openconnect/)

Para instalar o openconnect e conseguir se conectar à uma Cisco AnyConnect VPN, é necessário utilizar uma sequência de comandos no terminal do Linux:

`sudo apt-get update`
`sudo apt-get install openconnect`

Com estes dois comandos listados acima, é possível instalar o pacote `openconnect` em sua máquina, mas ainda é preciso configurá-lo para aceitar conexões com Cisco AnyConnect VPNs. Para isso, digite o comando abaixo para ativar o módulo TUN, necessário para este tipo de conexão:

`sudo /sbin/modprobe tun`

Com o módulo TUN ativado, podemos tentar nos conectar à uma VPN:

`sudo openconnect URL --authgroup="NOME_GRUPO" --user-="USUARIO"`

Assim, podemos nos conectar através do terminal do Linux. Porém, é um pouco trabalhoso ter que digitar este comando toda vez que for necessário se conectar à uma VPN.

#### Criando um script para se conectar à uma VPN

Para criarmos o script para se conectar "automaticamente" à uma VPN, precisaremos alterar um pouco a estrutura do comando citado acima, e também precisaremos daquela configuração de usuário para eliminar a necessidade de senha para comandos que precisam de nível administrativo do sistema. Caso não tenha executado este passo, [clique aqui](https://github.com/Monitora-Mobile-Training-Room/linux-guide/wiki/3\)-Configurar-usu%C3%A1rio).

A nova estrutura do comando ficará:

`echo 'SENHA' | sudo openconnect URL --authgroup="NOME_DO_GRUPO" --user="USUARIO" –passwd-on-stdin`

Com esta nova estrutura, a primeira parte do comando (`echo 'SENHA'`) imprime a senha e utiliza essa impressão de senha como entrada na segunda parte do comando, assim não precisaremos ficar digitando a senha toda vez que o script for executado.

Agora, basta apenas criar um arquivo NOME_ARQUIVO.sh contendo o comando acima e alterar as permissões de execução desse arquivo. Para alterar essas permissões de execução, basta digitarmos o seguinte comando no terminal:

`sudo chmod +x NOME_ARQUIVO.sh`

E para conseguir executar o script, basta digitar o seguinte comando dentro do diretório que está o arquivo com o script:

`./NOME_ARQUIVO.sh`

#### Criando um comando personalizado

No Linux, podemos criar um "novo comando" para ser utilizado no terminal, cria-se um apelido para alguma instrução ou sequência de instruções. Esse apelido é conhecido como um *alias*. 

Para criar um alias para facilitar a conexão à uma VPN, basta copiar ou mover o script criado anteriormente para dentro da pasta `/usr/local/bin/`:

- Copiar o script criado para a pasta: `sudo cp /caminho/NOME_ARQUIVO.sh /usr/local/bin/NOME_COMANDO`
- Mover o script criado para a pasta: `sudo mv /caminho/NOME_ARQUIVO.sh /usr/local/bin/NOME_COMANDO`

O primeiro parâmetro é o caminho completo do script que foi criado no passo anterior e o segundo parâmetro é o caminho específico do sistema operacional para criar um novo *alias*.

> Lembrando que ao copiar ou mover o script para dentro da pasta indicada, podemos renomear o script, removendo sua extensão de arquivo *.sh*. Assim, basta abrir o terminal e digitar `NOME_COMANDO` para executar o scrip e se conectar à VPN.

### [Próximo passo: EXTRAS](https://github.com/Monitora-Mobile-Training-Room/linux-guide/wiki/7\)-Extras)
