# git diff

## O que faz
Com o `git diff` eu vejo as diferenças entre arquivos, branches ou commits.

## Quando usar
Uso para conferir o que mudei antes de fazer um commit ou comparar minha branch com outra.

## Como usar

```bash
git diff                                     # mudanças que ainda não passaram pelo git add
git diff --staged                            # mudanças prontas para o commit
git diff origin/main                         # compara o que tenho com a main do remoto
git diff --no-index arquivo_a arquivo_b      # compara dois arquivos
```

## Exemplo prático
Alterei o `README.md` e quero revisar.

```bash
git diff README.md
```

O terminal mostra as linhas removidas com `-` e as adicionadas com `+`. Se a tela ficar parada no resultado, aperto `q` para sair.

## Observações
- Para comparar com o remoto atualizado, rodo `git fetch` antes.