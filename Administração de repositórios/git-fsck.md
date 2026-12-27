# git fsck

## O que faz
O nome vem de *File System Check*. Com ele eu verifico a integridade e a conexão dos objetos que o Git guarda.

## Quando usar
Uso como uma checagem de rotina ou quando desconfio que algo no repositório está corrompido.

## Como usar

```bash
git fsck          # verifica o repositório
git fsck --full   # faz a verificação completa
```

## Exemplo prático
Meu computador desligou no meio de um trabalho e quero saber se o repositório está bem.

```bash
git fsck
```

O Git analisa os objetos. Se houver problema, aparecem mensagens como `error` ou `missing`.

## Observações
- A mensagem `dangling` indica um objeto solto, sem nada apontando para ele. Normalmente não é um erro.