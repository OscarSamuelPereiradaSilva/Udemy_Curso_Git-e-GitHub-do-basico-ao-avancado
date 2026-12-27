# git shortlog

## O que faz
Com o `git shortlog` eu vejo um log resumido, com os commits agrupados pelo nome do autor.

## Quando usar
Uso para saber quais commits foram feitos no projeto e por quem.

## Como usar

```bash
git shortlog       # commits agrupados por autor
git shortlog -sn   # só a quantidade por autor, do maior para o menor
```

## Exemplo prático
Estou em um projeto em equipe e quero ver quem contribuiu.

```bash
git shortlog
```

Aparece o nome de cada autor, o total de commits entre parênteses e as mensagens deles.