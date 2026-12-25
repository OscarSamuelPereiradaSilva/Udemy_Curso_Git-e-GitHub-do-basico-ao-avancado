# git tag

## O que faz
Cria uma marcação em um commit específico. Funciona como um checkpoint do projeto.

## Quando usar
Para demarcar estágios do desenvolvimento, como a primeira versão pronta de um recurso.

A tag é diferente do stash: a tag marca um commit, e o stash guarda modificações que ainda não viraram commit.

## Como usar

```bash
git tag -a nome -m "mensagem"   # cria uma tag no commit atual
git tag                         # lista as tags
git show nome                   # mostra os detalhes da tag e do commit
git checkout nome               # visualiza o projeto naquele ponto
git push origin nome            # envia uma tag para o GitHub
git push origin --tags          # envia todas as tags
```

## Exemplo prático

```bash
git tag -a v1.0 -m "Primeira versão da tela de login"   # crio a tag
git show v1.0                                           # vejo os detalhes
git checkout v1.0                                       # vou até esse ponto
git checkout main                                       # volto para a main
git push origin v1.0                                    # envio a tag
```

- `git tag -a v1.0 -m "..."`: marca o commit atual com o nome `v1.0`.
- `git show v1.0`: exibe quem criou a tag, a data, a mensagem e o commit marcado.
- `git checkout v1.0`: os arquivos voltam a ficar como naquele ponto.
- `git checkout main`: volto para a versão atual.
- `git push origin v1.0`: a tag vai para o repositório remoto e outros devs podem usá-la.

## Observações
- Ao entrar em uma tag, fico em *detached HEAD* (fora de uma branch). Assim posso voltar ou avançar entre os checkpoints.
- O `git push` comum não envia a tag criada, por isso envio separadamente.

## O que aprendi
Tags ajudam a encontrar e compartilhar pontos importantes do projeto.