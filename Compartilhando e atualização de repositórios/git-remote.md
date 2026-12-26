# git remote

## O que faz
Gerencia os repositórios remotos ligados ao meu projeto.

## Quando usar
Para adicionar, conferir ou remover um repositório que quero acompanhar.

## Como usar

```bash
git remote -v                   # mostra os remotos e os links
git remote add origin <link>    # adiciona um remoto
git remote remove origin        # remove a ligação com o remoto
```

## Exemplo prático

```bash
git remote add origin https://github.com/usuario/projeto.git
git remote -v
```

- `git remote add origin ...`: liga meu repositório local ao do GitHub, com o apelido `origin`.
- `git remote -v`: mostra o link usado para buscar e para enviar.

## Observações
- Adicionar o remoto não envia os arquivos. Para isso uso `git push`.
- Remover o remoto não apaga o repositório no GitHub.