# git reset

## O que faz
Desfaz ações, movendo a branch atual para outro commit e/ou retirando arquivos da *staging area*.

## Como usar

```bash
git reset arquivo.txt        # tira o arquivo da staging area (desfaz o git add)
git reset --soft HEAD~1      # desfaz o último commit, mantendo tudo na staging area
git reset --mixed HEAD~1     # desfaz o último commit, mantendo as alterações nos arquivos (padrão)
git reset --hard HEAD~1      # desfaz o último commit e APAGA as alterações
```

`HEAD~1` significa "um commit antes do atual".

## Diferença entre os modos

| Modo | Histórico | Staging area | Arquivos |
|------|-----------|--------------|----------|
| `--soft` | volta | mantida | mantidos |
| `--mixed` | volta | limpa | mantidos |
| `--hard` | volta | limpa | descartados |

## Cuidado
O `--hard` apaga alterações de forma irreversível. Nunca uso em commits já enviados com `git push`.

## O que pratiquei
Adicionei um arquivo com `git add`, tirei da área de preparação com `git reset` e depois testei desfazer um commit com `--soft`.
