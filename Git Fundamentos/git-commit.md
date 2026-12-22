# git commit

## O que faz
Registra no histórico um "retrato" do projeto com tudo o que está na *staging area*. Cada commit tem um identificador (hash), autor, data e uma mensagem.

## Como usar

```bash
git commit -m "Mensagem descrevendo a alteração"
git commit -am "Mensagem"      # adiciona arquivos já rastreados e comita de uma vez
git commit --amend -m "Nova"   # corrige a mensagem do último commit
```

## Boas práticas
- Escrever mensagens curtas e claras, dizendo **o que** foi feito (ex.: `Adiciona arquivo git-add`).
- Fazer commits pequenos e frequentes, cada um com um propósito.
- O `-a` não inclui arquivos novos; para eles ainda é preciso usar `git add`.

## O que pratiquei
Fiz meu primeiro commit pelo terminal: adicionei o arquivo com `git add` e registrei com `git commit -m`. Depois conferi o resultado com `git log`.
