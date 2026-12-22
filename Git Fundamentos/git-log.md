# git log

## O que faz
Exibe o histórico de commits do repositório, do mais recente para o mais antigo, com hash, autor, data e mensagem.

## Como usar

```bash
git log                          # histórico completo
git log --oneline                # uma linha por commit
git log -n 5                     # apenas os 5 últimos commits
git log --graph --oneline --all  # mostra branches e merges em formato de grafo
git log --author="Nome"          # filtra por autor
```

Para sair da tela do log, pressiono `q`.

## O que pratiquei
Usei o `git log --oneline` para ver de forma resumida os commits que fiz ao longo do curso e identificar o hash de cada um.
