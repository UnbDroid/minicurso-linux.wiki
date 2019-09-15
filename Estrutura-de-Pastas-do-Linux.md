Uma das dificuldades de quem migra do Windows para o Linux é a dificuldade em compreender a estrutura de pastas do sistema. Essa estrutura é definida pelo Filesystem Hierarchy Standard (FHS) e é importante conhecer o básico dela para se sentir mais à vontade utilizando o sistema.

- `/`: Essa é a pasta raiz (root) do sistema. Todos os endereços absolutos de arquivos partem dela.

- `/bin`: Contém os binários do usuário essenciais para o funcionamento do sistema. Binários de programas como o Firefox podem ser instalados em `/usr/bin` e a pasta `/usr` pode estar em uma outra partição separada do sistema. No Manjaro, por padrão, a pasta `/bin` é apenas um link simbólico para `/usr/bin`.

- `/lib`: Contém as bibliotecas das quais os binários contidos em `/bin` dependem. De maneira similar, bibliotecas não-essenciais ficam guardadas em `/usr/lib` e, no Manjaro, a pasta `/lib` é apenas um link simbólico para `/usr/lib`. 

- `/usr`: Contém a instalação de todos os programas de usuário. Programas compilados localmente podem ser colocados em `/usr/local` para evitar que se misturem com instalações pré-compiladas.

- `/dev`: O Linux expõe os dispositivos disponíveis na forma de arquivos, e todos eles ficam nessa pasta. Por exemplo, `/dev/sda` é o primeiro drive SATA do sistema, onde provavelmente está seu HDD/SSD. Além disso, há dispositivos virtuais, ou seja, que não correspondem a um hardware. Um exemplo é o `/dev/random`, que produz números aleatórios.

- `/etc`: Contém arquivos de configuração do sistema. Note que arquivos de configuração dos usuários ficam em suas respectivas pastas _home_.

- `/home`: Contém as pastas _home_ de todos os usuários. Por exemplo, se você possui um usuário `bob`, você tem uma pasta em `/home/bob`. Cada usuário deve ter permissão de acesso apenas à sua respectiva pasta _home_.

- `/opt`: Contém pacotes de software opcionais. Frequentemente utilizado para instalar software proprietários que não obedecem à estrutura de pastas do sistema, como por exemplo o MATLAB.

- `/tmp`: Contém arquivos temporários. É apagada toda vez que o sistema é reiniciado. Em alguns sistemas, como o Manjaro, a  pasta `/tmp` é montada diretamente em memória RAM.