## Usuários

Os usuários no Linux podem ser seres humanos utilizando o sistema ou usuários do sistema - utilizados para iniciar tarefas como bancos de dados executando em plano de fundo, por exemplo.

Cada usuário possui seu ID, um número único para cada usuário. O usuário `root`, ou seja, o usuário que detém todas as permissões, é sempre o ID 0.

## Grupos

Grupos são conjuntos de usuários utilizados para facilitar o gerenciamento de permissões. Da mesma maneira que os usuários, grupos também possuem ID.

Cada usuário possui um grupo primário com o mesmo nome que o seu.

## Permissões de arquivos

Ao executar o comando `ls -l` em uma pasta, temos um retorno similar a isso:

```
drwxr-xr-x 2 user user 4096 Jan  9 10:11 documents
-rw-r--r-- 1 user user  675 Jan  7 12:05 test.txt
drwxr-xr-x 4 user user 4096 Jan  7 14:55 public
```

Os 10 caracteres da primeira coluna são as permissões de acesso associadas a cada arquivo.

O primeiro caractere define o tipo do arquivo: `s` para arquivos especiais, `d` para diretórios (pastas) e `-` para arquivos comuns.

Os próximos 9 são divididos em 3 grupos, da esquerda para a direita: permissões do usuário, permissões do grupo e permissões gerais.

A segunda coluna contém o número de arquivos contidos no diretório. A terceira coluna contém o nome do usuário a quem o arquivo pertence. A quarta coluna contém o nome do grupo ao qual o arquivo pertence.

Deste modo, no exemplo `- rwxr-xr-x`, todos têm permissão para execução e leitura, mas apenas o usuário dono do arquivo pode escrever nele.

Para editar as permissões, é utilizado o comando `chmod`. Para editar a propriedade do arquivo, é utilizado o comando `chown`.