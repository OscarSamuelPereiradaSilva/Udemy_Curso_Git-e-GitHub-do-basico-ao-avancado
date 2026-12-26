# git submodule

## O que faz
Permite ter um projeto dentro de outro, mantendo os históricos separados.

## Quando usar
Quando meu projeto depende de outro que tem o próprio repositório.

## Como usar

```bash
git submodule add <repo>                      # adiciona um submódulo
git submodule                                 # lista os submódulos
git submodule update --init                   # baixa os submódulos após um clone
git push --recurse-submodules=on-demand       # envia o submódulo e o projeto principal
```

## Exemplo prático

```bash
git submodule add https://github.com/usuario/biblioteca.git
git commit -m "Adicionando a biblioteca como submódulo"
```

Depois de mudar algo dentro do submódulo:

```bash
cd biblioteca
git checkout main
git add .
git commit -m "Ajustando a biblioteca"
cd ..
git add biblioteca
git commit -m "Atualizando a versão da biblioteca"
git push --recurse-submodules=on-demand
```

- `git submodule add`: baixa o projeto em uma pasta e cria o arquivo `.gitmodules`.
- Primeiro `commit` dentro da pasta: salva a mudança no submódulo.
- `git add biblioteca` e `commit`: o projeto principal passa a apontar para a nova versão.
- `git push --recurse-submodules=on-demand`: envia o submódulo primeiro e depois o projeto principal.

## Observações
- Faço o `commit` no submódulo antes do `commit` no projeto principal.