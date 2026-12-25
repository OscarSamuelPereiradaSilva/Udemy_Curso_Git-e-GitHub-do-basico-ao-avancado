# git stash

## O que faz
Guarda temporariamente as modificações que ainda não viraram commit e deixa os arquivos como estavam no último commit.

## Quando usar
Quando quero testar outra solução ou trocar de branch sem perder o código que comecei e sem fazer um commit pela metade.

## Como usar

```bash
git stash                    # guarda as modificações atuais
git stash -u                 # guarda também os arquivos novos (não rastreados)
git stash list               # lista os stashes guardados
git stash apply stash@{0}    # recupera um stash e mantém ele na lista
git stash pop                # recupera o mais recente e tira da lista
git stash drop stash@{0}     # apaga um stash específico
git stash clear              # apaga todos os stashes
```

## Exemplo prático

```bash
git stash                  # guardo o que estava fazendo
git checkout main          # vou resolver outra coisa na main
git checkout tela-login    # volto para a minha branch
git stash list             # vejo o que está guardado
git stash pop              # volto a trabalhar de onde parei
```

- `git stash`: as modificações saem dos arquivos e ficam guardadas.
- `git checkout main` e `git checkout tela-login`: troco de branch e depois volto.
- `git stash list`: aparece algo como `stash@{0}`, que é o mais recente.
- `git stash pop`: as modificações voltam para os arquivos e o stash sai da lista (se der conflito, ele continua guardado).

## Observações
- O `git stash` comum não guarda arquivos novos que nunca passaram pelo `git add`. Para isso, uso `-u`.
- A lista de stashes é do repositório todo, não só de uma branch. Por isso o `git stash clear` apaga tudo e uso com cuidado.

## O que aprendi
O stash serve para pausar um trabalho e continuar depois.