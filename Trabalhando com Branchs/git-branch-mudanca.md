# Mudança de branch (git checkout -b)

## O que faz
Cria uma nova branch **e já muda para ela** em um único comando.

## Como usar

```bash
git checkout -b nome-da-branch   # cria e muda para a nova branch
git checkout nome-da-branch      # muda para uma branch que já existe
git switch nome-da-branch        # forma mais moderna de trocar de branch
git switch -c nome-da-branch     # forma moderna de criar e trocar
```

`git checkout -b nome` equivale a executar `git branch nome` e depois `git checkout nome`.

## Dica
Antes de trocar de branch, faço commit (ou guardo) minhas alterações, para não levá-las por engano para outra branch. Confiro onde estou com `git branch` ou `git status`.

## O que pratiquei
Usei `git checkout -b` para criar uma branch de testes e já começar a trabalhar nela.
