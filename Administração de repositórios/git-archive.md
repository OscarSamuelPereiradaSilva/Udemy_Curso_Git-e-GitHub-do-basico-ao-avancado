# git archive

## O que faz
Com o `git archive` eu transformo os arquivos de uma branch, tag ou commit em um arquivo compactado, como um `.zip`.

## Quando usar
Uso quando quero entregar ou guardar uma cópia do projeto sem levar junto o histórico do Git.

## Como usar

```bash
git archive --format zip --output nome.zip nome-da-branch
```

- `--format zip`: escolho o tipo do arquivo.
- `--output nome.zip`: escolho o nome do arquivo gerado.

## Exemplo prático
Terminei uma versão do projeto e quero mandar para um colega.

```bash
git archive --format zip --output master_files.zip master
```

Depois de rodar, aparece o `master_files.zip` na pasta em que estou, com os arquivos commitados na `master`. Se minha branch principal for a `main`, uso `main` no final.

## Observações
- O que ainda não teve commit fica fora do zip.