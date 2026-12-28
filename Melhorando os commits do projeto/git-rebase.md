# git rebase

## O que faz
Com o `git rebase` eu reaplico os commits de uma branch em cima de outra. No modo interativo (`-i`), também posso organizar esses commits antes de compartilhar: juntar vários em um ou mudar as mensagens.

## Quando usar
Uso com a solução chamada **private branch**: crio uma branch que não vou compartilhar no repositório e faço nela os commits que quiser enquanto resolvo o problema. Quando termino, faço o rebase para deixar o histórico organizado.

## Como usar

```bash
git rebase main                        # leva a branch atual para cima da main
git rebase -i main minha-funcionalidade # organiza os commits da minha branch
git rebase --continue                  # continua depois de resolver um conflito
git rebase --abort                     # cancela e volta como estava
```

No modo interativo, o Git abre uma lista de commits, e eu escolho o que fazer com cada um:

- `pick`: mantém o commit.
- `reword`: mantém o commit e muda a mensagem.
- `squash`: junta o commit com o que está acima na lista.
- `drop`: remove o commit.

## Exemplo prático
Criei a branch `tela-login` e fiz três commits pequenos. Antes de compartilhar o trabalho, quero transformar em um só.

```bash
git rebase -i main tela-login
```

Aparece uma lista parecida com esta:

```text
pick a1b2c3d Cria tela de login
pick b2c3d4e Arruma botão
pick c3d4e5f Corrige texto
```

Eu altero para:

```text
reword a1b2c3d Cria tela de login
squash b2c3d4e Arruma botão
squash c3d4e5f Corrige texto
```

Depois salvo e fecho o editor. O Git me deixa ajustar as mensagens, e os três commits viram um só.

## Boas práticas na mensagem do commit
- Separo o assunto do corpo com uma linha em branco.
- Escrevo o assunto com no máximo 50 caracteres e começo com letra maiúscula.
- Limito cada linha do corpo a 72 caracteres.
- No corpo, explico o que mudou e por quê, sem descrever como o código foi escrito.

Exemplo:

```text
Adiciona tela de login

A tela permite que o usuário entre na conta antes de
acessar as informações do projeto.
```

## Observações
- O rebase reescreve o histórico, por isso evito usar em commits que já foram compartilhados.