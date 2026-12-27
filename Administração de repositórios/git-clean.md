# git clean

## O que faz
Com o `git clean` eu removo os arquivos não rastreados, ou seja, aqueles em que nunca usei `git add`.

## Quando usar
Uso quando arquivos gerados automaticamente atrapalham a visualização do que é realmente importante.

## Como usar

```bash
git clean -n    # só mostra o que seria apagado
git clean -f    # apaga os arquivos não rastreados
git clean -fd   # apaga também as pastas não rastreadas
```

## Exemplo prático
Meu programa criou um arquivo `teste.log` que não quero manter.

```bash
git clean -n
git clean -f
```

O primeiro comando me avisa que o `teste.log` seria removido. Depois de conferir, o segundo apaga o arquivo.

## Observações
- O que o `git clean` apaga não dá para recuperar pelo Git, por isso sempre rodo o `-n` antes.
- Arquivos listados no `.gitignore` não são apagados por esses comandos.