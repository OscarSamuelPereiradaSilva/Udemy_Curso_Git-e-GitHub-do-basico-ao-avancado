# git branch

## O que faz
Gerencia as *branches* (ramificações). Uma branch é uma linha independente de desenvolvimento, que permite criar e testar mudanças sem mexer na branch principal (`main`).

## Como usar

```bash
git branch                  # lista as branches locais (a atual aparece com *)
git branch -a               # lista também as branches remotas
git branch nova-branch      # cria uma branch (sem mudar para ela)
git branch -m novo-nome     # renomeia a branch atual
git branch -d nome          # apaga uma branch já mesclada
```

## Arquivos relacionados
- Mudança de branch: `git-branch-mudanca.md`
- Exclusão de branch: `git-branch-deletar.md`

## O que pratiquei
Criei uma branch nova com `git branch` e listei as existentes para conferir qual estava ativa.
