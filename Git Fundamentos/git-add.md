# git add

## O que faz
Adiciona alterações à *staging area* (área de preparação). Somente o que está nessa área entra no próximo commit.

## Como usar

```bash
git add arquivo.txt     # adiciona um arquivo específico
git add pasta/          # adiciona uma pasta inteira
git add .               # adiciona tudo o que mudou a partir da pasta atual
git add -A              # adiciona todas as mudanças do repositório (inclusive remoções)
git add -p              # escolhe, trecho por trecho, o que será adicionado
```

## Fluxo básico
1. Altero ou crio um arquivo.
2. `git add arquivo.txt`
3. `git status` para confirmar que ele está em *Changes to be committed*.
4. `git commit -m "mensagem"`

## O que pratiquei
Criei o arquivo `git-add.txt`, adicionei com `git add` e conferi com `git status` que ele passou a aparecer como pronto para commit.

## Observação
Para tirar um arquivo da área de preparação sem perder a alteração, uso `git reset arquivo.txt` (veja `git-reset.md`).
