### Windows:
Para criar um pendrive bootável a partir do Windows, basta utilizar um programa bem simples chamado USBWriter, que pode ser baixado através deste [link](https://sourceforge.net/projects/usbwriter/).

> Para utilizar o USBWriter, basta abrí-lo, selecionar a ISO desejada, selecionar o pendrive a ser formatado e clicar em *Write*.

![USBWriter](https://github.com/Monitora-Mobile-Training-Room/linux-guide/blob/master/imgs/usbwriter.png)

### Linux:
Para criar um pendrive bootável a partir do Linux, basta digitar os seguintes comandos no terminal:

`sudo fdisk -l`

![USBWriter](https://github.com/Monitora-Mobile-Training-Room/linux-guide/blob/master/imgs/fdisk.png)

Este comando irá listar os discos disponíveis na sua máquina, isso inclui o pendrive que deve estar na porta USB. Memorize o nome do disco que corresponde ao pendrive e cuidado para não errar, o nome deverá ser algo como `/dev/sdX`, onde X é o número do pendrive.

Depois digite o comando:

`dd if=caminho/image.iso of=/dev/sdaX`

Talvez seja necessário o prefixo `sudo` na frente do comando, caso seu usuário não tenha permissões administrativas. Esse comando irá pegar todo o conteúdo do arquivo *image.iso* e salvá-lo bit a bit dentro do pendrive.

Caso seu computador ainda não tenha isso habilitado, habilite o Boot Menu na BIOS da sua máquina antes de tentar formatá-lo.

#### Agora é só formatar! 

Se tudo der certo e a máquina for reiniciada sem a necessidade do pendrive bootável, maravilha! 

### [Próximo passo: Configurar usuário](https://github.com/Monitora-Mobile-Training-Room/linux-guide/wiki/3\)-Configurar-usu%C3%A1rio)

#### Mas... *Talvez*, um erro do tipo possa surgir ao reiniciar a máquina sem o pendrive bootável...

![Erro](https://github.com/Monitora-Mobile-Training-Room/linux-guide/blob/master/imgs/noBootableDevice.jpg)

Caso isso aconteça, os arquivos de boot do Linux instalado não estão sendo acessados por falta de permissão. E, para configurar a BIOS da máquina para acessar os arquivos de boot do Linux basta acessarmos a BIOS e alterarmos as seguintes configurações:

- Boot Mode: UEFI
- Secure Boot: Enabled

![step-1](https://github.com/Monitora-Mobile-Training-Room/linux-guide/blob/master/imgs/no-boot-1.png)

Depois, selecione a opção:
- *Select an UEFI file as trusted for executing* :arrow_right: HDD :arrow_right: EFI :arrow_right: < ubuntu > :arrow_right: shimx64.efi adicione alguma observação na caixa de texto e clique em *Yes*

![step-2](https://github.com/Monitora-Mobile-Training-Room/linux-guide/blob/master/imgs/no-boot-2.png)

> Lembrando que esse guia foi desenvolvido utilizando um **Acer Aspire E 15**, e a BIOS de sua máquina pode ser um pouco diferente.

### [Próximo passo: Configurar usuário](https://github.com/Monitora-Mobile-Training-Room/linux-guide/wiki/3\)-Configurar-usu%C3%A1rio)