Após efetuar o primeiro é commit, é nessário definir uma Tag para a versão inicial:
```shell
# definindo tag inicial
git tag -a v1.0.0 -m "Primeira versão"
```

Supondo que ocorreu alguma necessidade de corrigir algum bug, uma das abordagens é seguir o padrão _Feature Branch_:
> Para cada alteração, é criado uma nova _branch _a partir de uma outra, de tal modo que, cada alteração é tratada de forma isolada, necessitando que no final de cada _feature branch_ seja realizado o **_merge_** com a _master_

Iniciando uma nova branch
```shell
# git checkout 'nome_da_branch', altera para a branch passada
git checkout master

# git checkout -b 'nome_da_nova_branch', cria uma nova branch e já efetua a alteração para ela
git checkout -b DEV_C1
```

Após finalizar as alterações, é necessário salvar todas elas. Através do comando _git status_, é possível visualizar todos os arquivos adicionados e/ou com alterações.
```shell
git status
```

Visualizando todos os arquivos, é necessário adicioná-los para um respectivo _commit_, de tal modo que, os arquivos adicionados serão referenciados pelo _commit_. Para adicionar os arquivos, é utilizado o comando _git add 'nome_do_arquivo'_ e assim adicionar de forma individual, ou executar o comando _git add *_, que será adicionado todos os arquivos criados e/ou modificados.

```shell
# adicionando todos arquivos
git add *

# efetuando commit com comentário
git commit -m "Correção de bug 1"

# ENVIANDO ALTERAÇÕES
# o nome origin, indica a URL que foi configurada durante a inicialização do Git
# o nome DEV_C1, indica o nome da branch que criamos
# o comando push, irá empurrar todas alterações no repositório (origin) na branch (DEV_C1)
git push origin DEV_C1

# definindo uma nova versão do sistema (tag)
git tag -a v1.0.1 -m "Correção de bug 1"

# listando todas tags
git tag
```

De forma resumida, o que ocorre é o seguinte:
1. Precisou corrigir bug, cria-se uma nova branch (feature branch)
2. Finalizou todas alterações, efetuar o commit e push
3. Definir uma tag incrementando o último número. [Para saber mais clique aqui](https://github.com/alexandresvloja/MelhoresPraticas/wiki/Sugest%C3%A3o-para-definir-a-vers%C3%A3o-do-software)
4. Listar todas as tags para confirmar a criação da mesma
