# Fluxo de trabalho com Git e GitHub

O Git registra alterações no projeto. O GitHub recebe as branches e permite revisar as entregas. Uma **branch** é uma linha de trabalho separada. Um **commit** registra um conjunto de mudanças. Um **Pull Request (PR)** pede que o Tech Lead revise e incorpore sua branch à `main`.

## 1. Clone o repositório

- **Com fork:** no GitHub, crie uma cópia com **Fork** no repositório do professor. Clone seu fork. O remoto `origin` aponta para seu fork. Cadastre `upstream` para acompanhar a `main` do professor.
- **Como colaborador:** aceite o convite do professor e clone o repositório dele. O remoto `origin` aponta para esse repositório.

Substitua os nomes em maiúsculas pelas URLs HTTPS copiadas no botão **Code** do GitHub. Execute `git remote add upstream` apenas na configuração inicial de um fork.

```bash
git clone URL_DO_REPOSITORIO_A_CLONAR
cd mini-registradora
git status
```

No fluxo com fork, use também:

```bash
git remote add upstream URL_DO_REPOSITORIO_DO_PROFESSOR
git remote -v
```

## 2. Atualize a `main` e crie uma branch

Confira se você terminou ou guardou o trabalho anterior com `git status`. Use o bloco que corresponde à sua forma de acesso.

**Fork**

```bash
git switch main
git pull --ff-only upstream main
git push origin main
```

**Colaborador**

```bash
git switch main
git pull --ff-only origin main
```

`git pull` traz as atualizações do remoto. `--ff-only` só permite atualizar quando o Git consegue avançar a `main` local diretamente. Se o Git informar que as branches divergiram, mostre a mensagem ao professor antes de sincronizar.

Para a primeira demanda fictícia da RegistroPay, crie a branch indicada em [DEM-001](../demandas/DEM-001.md).

```bash
git switch -c feat/DEM-001-conhecendo-dados
git status
```

`git switch -c` cria e seleciona a nova branch. Use `git switch NOME_DA_BRANCH` para voltar a uma branch já existente.

## 3. Desenvolva e registre a alteração

Abra seu notebook, resolva as tarefas e reinicie o kernel para executar tudo em ordem. Revise o arquivo e salve. Use `git add` com o caminho do notebook para preparar a mudança, `git commit` para registrá-la e `git push` para publicar a branch no `origin`.

```bash
git status
git add notebooks/DEM-001.ipynb
git status
git commit -m "feat: realiza consultas iniciais da DEM-001"
git push -u origin feat/DEM-001-conhecendo-dados
```

Se o Git solicitar seu nome e e-mail ao fazer o primeiro commit, configure-os apenas no clone atual com `git config --local user.name "Seu Nome"` e `git config --local user.email "SEU_EMAIL"`. O GitHub fornece um endereço `noreply` nas configurações da conta para quem prefere usá-lo.

## 4. Abra um Pull Request

1. No GitHub, abra o repositório do professor e vá a **Pull requests > New pull request**.
2. Se você trabalha como colaborador, selecione `main` na base e sua branch de entrega em **compare**. Se usa fork, clique em **compare across forks** e escolha a `main` do professor como base e sua branch do fork como origem.
3. Confira a aba **Files changed**, use `DEM-001 - Conhecendo os dados` como título e preencha o [template de PR](../.github/pull_request_template.md) com o que implementou e como conferiu o notebook.
4. Crie o PR e solicite a revisão do professor em **Reviewers**, se a opção estiver disponível. Envie o link ao professor pelo canal combinado na aula.

[Guia oficial para criar um Pull Request a partir de um fork](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request-from-a-fork).

## 5. Aplique as correções da revisão

Leia os comentários do professor na aba **Files changed**. Volte à mesma branch, faça as correções, execute novamente o notebook desde o início e adicione um novo commit.

```bash
git switch feat/DEM-001-conhecendo-dados
git status
git add notebooks/DEM-001.ipynb
git commit -m "fix: aplica revisao da DEM-001"
git push
```

O PR recebe o novo commit automaticamente. Responda aos comentários relevantes no PR e peça outra revisão. O professor conclui o merge após aprovar a entrega.

## 6. Prepare a próxima demanda

Assim que o GitHub marcar o PR como **Merged**, volte à `main` e atualize-a com o comando do seu fluxo no passo 2. Em seguida, remova a branch local que você já entregou.

```bash
git branch -d feat/DEM-001-conhecendo-dados
git status
```

Se o professor fez o merge condensando vários commits em um só (**squash**), `git branch -d` pode recusar a exclusão. Confira se o PR está marcado como **Merged** e se todas as mudanças que você precisa guardar estão na `main`. Após essa conferência, `git branch -D feat/DEM-001-conhecendo-dados` exclui a branch local. Crie a próxima branch a partir da `main` atualizada. [Sincronização de forks no GitHub](https://docs.github.com/en/pull-requests/how-tos/work-with-forks/syncing-a-fork).
