# Deletar branch (git branch -d)

## O que faz
Remove uma branch que não é mais necessária, normalmente depois de ela ter sido mesclada (*merge*) na branch principal.

## Como usar

```bash
git branch -d nome-da-branch                 # apaga localmente (só se já foi mesclada)
git branch -D nome-da-branch                 # apaga localmente à força, mesmo sem merge
git push origin --delete nome-da-branch      # apaga a branch no repositório remoto (GitHub)
```

## Cuidados
- Não é possível apagar a branch em que estou; antes mudo para outra (ex.: `git checkout main`).
- O `-D` descarta commits que não foram mesclados, então só uso com certeza.

## O que pratiquei
Mudei para a `main` e apaguei a branch de testes com `git branch -d`, conferindo depois com `git branch`.
