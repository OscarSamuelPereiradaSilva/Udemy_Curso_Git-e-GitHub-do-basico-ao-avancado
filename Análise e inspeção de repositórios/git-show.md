# git show

## O que faz
Com o `git show` eu vejo os detalhes de um commit: autor, data, mensagem e o que mudou nos arquivos. Sem informar nada, ele mostra o último commit da branch atual.

## Quando usar
Uso quando quero entender o que foi feito em um commit ou ver as informações de uma tag.

## Como usar

```bash
git show                   # último commit
git show <id_do_commit>    # um commit específico
git show <tag>             # informações de uma tag
```

## Exemplo prático
Quero conferir o que entrou na minha versão `v1.0`.

```bash
git show v1.0
```

Aparecem os dados da tag, o commit marcado e as modificações dele. Para sair, aperto `q`.