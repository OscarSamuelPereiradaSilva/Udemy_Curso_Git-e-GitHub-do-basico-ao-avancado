# git merge

## O que faz
Une o trabalho de duas branches. As mudanças da branch que eu informar entram na branch em que estou.

## Quando usar
Quando termino algo em uma branch separada e quero levar para a `main`. Também é por meio do merge que recebemos as atualizações de outros devs.

## Como usar

```bash
git merge nome-da-branch   # une a branch informada na branch atual
git merge --abort          # cancela um merge que deu conflito
```

## Exemplo prático

```bash
git checkout main              # vou para a branch que vai receber as mudanças
git merge tela-login           # trago o que foi feito na branch tela-login
git log --oneline              # confiro os commits
```

- `git checkout main`: passo a trabalhar na `main`.
- `git merge tela-login`: os commits da `tela-login` passam a fazer parte da `main`. A `tela-login` continua existindo.
- `git log --oneline`: mostra o histórico resumido, já com os commits que vieram da outra branch.

## Observações
- Se as duas branches mudaram a mesma parte de um arquivo, pode dar conflito. Nesse caso abro o arquivo, escolho o que fica, uso `git add` e depois `git commit`.
- Para receber atualizações do GitHub, uso o `git pull`, que busca as mudanças e junta com a minha branch.

## O que aprendi
Antes do merge, preciso estar na branch que vai receber as mudanças.