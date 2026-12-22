# git status

## O que faz
Mostra a situação atual do repositório: quais arquivos foram modificados, quais estão prontos para o commit (na *staging area*) e quais ainda não são rastreados pelo Git. É o comando que mais uso para me orientar antes de qualquer outra ação.

## Como usar

```bash
git status        # visão completa
git status -s     # visão resumida (uma linha por arquivo)
```

## Como interpretar a saída
- **Untracked files:** arquivos novos que o Git ainda não acompanha.
- **Changes not staged for commit:** arquivos modificados, mas ainda não adicionados com `git add`.
- **Changes to be committed:** arquivos já adicionados, prontos para o `git commit`.

## O que pratiquei
Usei o `git status` antes e depois do `git add` e do `git commit` para acompanhar o caminho de um arquivo: de *untracked* até *committed*.
