# git mv

## O que faz
Move ou renomeia um arquivo e já registra a mudança no Git, sem precisar de passos extras.

## Como usar

```bash
git mv nome-antigo.txt nome-novo.txt     # renomeia
git mv arquivo.txt pasta/arquivo.txt     # move para outra pasta
```

Equivale a fazer `mv` (ou renomear pelo explorador de arquivos) e depois `git add` no novo nome e `git rm` no antigo.

## Depois do comando
A mudança fica pronta para commit. Confirmo com `git status` (aparece como *renamed*) e finalizo com `git commit -m "Renomeia arquivo"`.

## O que pratiquei
Renomeei o arquivo `git-mv.txt` usando `git mv` e vi no `git status` que o Git identificou a renomeação.
