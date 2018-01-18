1. Instalar o Git
2. Criar um repositório em um servidor
3. Navegar até a pasta do projeto, clicar com o botão direito e iniciar o Git Bash

     ![Iniciando git bash](https://image.ibb.co/b3GqP6/iniciar_git_bash.png)

4. Seguir com os seguintes comandos:
```shell
# Iniciando com o GIT
git init

# Definindo URL remota 'origin'
git remote add origin  https://github.com/alexandresvloja/MelhoresPraticas

# Adicionando todos os arquivos alterados
git add *

# Commit com comentário
git commit -m "Primeiro commit"

# Push
git push origin master
```