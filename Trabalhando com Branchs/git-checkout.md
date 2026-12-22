# git checkout

## O que faz
Move o Git entre versões do projeto: troca de branch, volta a um commit específico ou restaura arquivos.

## Como usar

```bash
git checkout nome-da-branch      # muda para outra branch
git checkout -b nova-branch      # cria uma branch e muda para ela
git checkout <hash-do-commit>    # visualiza o projeto em um commit antigo
git checkout -- arquivo.txt      # descarta alterações não commitadas de um arquivo
```

## Observações
- Ao entrar em um commit antigo, fico em *detached HEAD* (cabeça solta). Para voltar, uso `git checkout main`.
- Nas versões atuais do Git, o `checkout` foi dividido em `git switch` (trocar de branch) e `git restore` (restaurar arquivos), que são mais claros.
- `git checkout -- arquivo` apaga as alterações sem possibilidade de recuperá-las, então uso com cuidado.

## O que pratiquei
Troquei de branch com `git checkout` e testei como voltar para a `main`.
