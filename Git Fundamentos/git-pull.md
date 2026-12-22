# git pull

## O que faz
Atualiza meu repositório local com as mudanças que existem no repositório remoto. Na prática, faz um `git fetch` (baixa as novidades) seguido de um `git merge` (junta com o meu trabalho).

## Como usar

```bash
git pull                   # atualiza a branch atual
git pull origin main       # atualiza a partir da branch main do remoto
git pull --rebase          # reaplica meus commits por cima dos novos, mantendo o histórico linear
```

## Quando usar
Antes de começar a trabalhar e antes de um `git push`, para evitar conflitos com alterações feitas por outras pessoas (ou por mim, em outro computador).

## O que pratiquei
Usei o `git pull` para sincronizar meu repositório local com o conteúdo do GitHub.
