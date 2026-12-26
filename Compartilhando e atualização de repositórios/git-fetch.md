# git fetch

## O que faz
Busca no repositório remoto as branches, tags e commits que o meu Git ainda não conhece, sem mudar os meus arquivos.

## Quando usar
Quando quero ver as novidades antes de juntar, ou usar a branch de outro dev do time.

## Como usar

```bash
git fetch            # busca as novidades do remoto padrão
git fetch --all      # busca de todos os remotos
git fetch --tags     # busca também todas as tags
```

## Exemplo prático

```bash
git fetch                    # atualizo o que o Git conhece do remoto
git branch -r                # vejo as branches remotas
git checkout tela-cadastro   # entro na branch de outro dev
```

- `git fetch`: as novidades são baixadas, mas meus arquivos continuam iguais.
- `git branch -r`: aparecem nomes como `origin/tela-cadastro`.
- `git checkout tela-cadastro`: se ainda não tenho essa branch, o Git cria uma local ligada à remota.

## Observações
- O `fetch` só busca. Para juntar as mudanças, uso `git merge` ou `git pull`.