1. Obtenha os materiais:
    - Flash drive de pelo menos 8GB onde ficará a imagem de instalação (FD1)
    - Flash drive de pelo menos 8GB onde será instalado o Manjaro (FD2)
    - [Imagem do Manjaro mais recente](https://manjaro.org/download/kde/)
    - [Software para gravar a imagem no flash drive](https://www.balena.io/etcher/)

2. Grave a imagem do Manjaro no FD1:
    - Insira o FD1 na sua porta USB
    - Execute o balenaEtcher
    - Selecione a imagem do Manjaro
    - Selecione o drive correto caso ele não tenha sido selecionado automaticamente (**atenção**: o drive escolhido será sobrescrito e você perderá os dados contidos nele)
    - Clique em _Flash!_ e aguarde o término da operação

3. Dê boot na sua máquina a partir do FD1
    - Durante a inicialização da máquina, pressione `Delete|F1|F11|F12` (depende do fabricante da sua placa-mãe)
    - Após acessar a BIOS, procure pela configuração de `Boot Override` e selecione o FD1 como _boot device_
    - Aparecerá um menu. Com as setas e o botão enter, selecione a opção **Boot Manjaro**

4. Instale o Manjaro no FD2
    - Conecte o sistema à internet através da interface gráfica (opcional)
    - Selecione a opção Launch Installer na janela que aparecer e siga as instruções. Na seção Partitions, selecione o FD2 e a opção Erase Disk. Escolha a opção No Swap e o Master Boot Record do FD2 como local de instalação do boot loader.
    - Muito cuidado ao selecionar o drive onde será instalado o Manjaro. Certifique-se de que foi selecionado o FD2.
    - Ao final da operação, reinicie a máquina dando boot através do FD2.