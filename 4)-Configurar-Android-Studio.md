Para instalarmos o Android Studio, podemos baixá-lo através [deste link](https://developer.android.com/studio/index.html). Depois de iniciar o download, automaticamente o site irá te redirecionar para as instruções necessárias para terminar a instalação do Android Studio, mas caso prefira, os mesmo passos estão replicados logo abaixo:

- Descompacte o arquivo .zip baixado em um local adequado para os aplicativos, como dentro de /usr/local/ para o seu perfil de usuário ou de /opt/ para usuários compartilhados.
- Para inicializar o Android Studio, abra um terminal, navegue até o diretório android-studio/bin/ e execute studio.sh.
- Selecione se você quer ou não importar as configurações anteriores do Android Studio e clique em OK.
- O assistente de configuração do Android Studio orientará você durante o resto da configuração, incluindo o download dos componentes do Android SDK necessários para o desenvolvimento.
> Observação: Se você estiver executando uma versão do Ubuntu de 64 bits, será necessário instalar algumas bibliotecas de 32 bits com o comando a seguir: <br/>
> `sudo apt-get install lib32z1 lib32ncurses5 lib32bz2-1.0 lib32stdc++6`
- **Vá em Tools → Create Desktop Entry** para criar um atalho do Android Studio na lista de aplicações ou adicione android-studio/bin/ à variável de ambiente PATH para poder iniciar o Android Studio de qualquer diretório.

E basicamente é isso, o Android Studio está instalado e pronto para ser usado.

### [Próximo passo: Configurar o Git](https://github.com/Monitora-Mobile-Training-Room/linux-guide/wiki/5\)-Configurar-o-Git)