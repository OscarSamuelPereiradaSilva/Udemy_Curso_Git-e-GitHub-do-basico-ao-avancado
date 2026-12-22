# git clone

## O que faz
Baixa uma cópia completa de um repositório remoto (por exemplo, do GitHub) para o meu computador, incluindo todo o histórico e as branches.

## Como usar

```bash
git clone https://github.com/usuario/repositorio.git
git clone https://github.com/usuario/repositorio.git minha-pasta   # escolhe o nome da pasta
git clone --branch nome-da-branch https://github.com/usuario/repositorio.git
```

Depois de clonar, entro na pasta criada com `cd repositorio`. O remoto já fica configurado com o nome `origin`.

## O que pratiquei
Cliquei no botão **Code** do repositório no GitHub, copiei a URL e usei `git clone` para trazer o projeto para minha máquina.
