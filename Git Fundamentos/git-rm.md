# git rm

## O que faz
Remove um arquivo do projeto **e** do controle de versão. A exclusão fica pronta para o próximo commit.

## Como usar

```bash
git rm arquivo.txt             # apaga o arquivo e registra a remoção
git rm -r pasta/               # apaga uma pasta inteira
git rm --cached arquivo.txt    # para de rastrear, mas mantém o arquivo no computador
git rm -f arquivo.txt          # força a remoção, mesmo com alterações não commitadas
```

## Quando usar `--cached`
Quando adicionei um arquivo por engano (ex.: senhas ou arquivos que devem estar no `.gitignore`) e quero que o Git o esqueça sem apagá-lo da minha máquina.

## O que pratiquei
Removi o arquivo `git-rm.txt` com `git rm`, conferi com `git status` e finalizei com `git commit`.
