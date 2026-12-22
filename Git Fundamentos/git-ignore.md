# .gitignore

## O que é
Não é um comando, e sim um arquivo de configuração chamado `.gitignore`. Nele listo arquivos e pastas que o Git deve ignorar, como senhas, dependências e arquivos temporários.

## Como usar
Crio o arquivo `.gitignore` na raiz do repositório e escrevo um padrão por linha:

```gitignore
# ignora um arquivo específico
senhas.txt

# ignora todos os arquivos com uma extensão
*.log

# ignora uma pasta inteira
node_modules/

# ignora tudo, exceto um arquivo
!importante.log
```

## Observação importante
O `.gitignore` só vale para arquivos ainda **não rastreados**. Se o arquivo já foi commitado, preciso pedir ao Git para esquecê-lo:

```bash
git rm --cached arquivo.txt
```

## O que pratiquei
Criei um `.gitignore`, listei um arquivo nele e usei `git status` para confirmar que o Git deixou de mostrá-lo como novo.
