# git pull

## O que faz
Recebe as atualizações do repositório remoto e junta com a branch em que estou. É como um `git fetch` seguido da união das mudanças.

## Quando usar
Para atualizar a `main` (ou `master`) ou receber o trabalho de um dev quando estamos na mesma branch.

## Como usar

```bash
git pull                        # atualiza a branch atual
git pull origin nome-da-branch  # traz uma branch específica para a atual
```

## Exemplo prático

```bash
git checkout main   # entro na main
git pull            # recebo as atualizações
git log --oneline   # confiro os commits
```

- `git checkout main`: passo para a branch que quero atualizar.
- `git pull`: os commits novos chegam e os arquivos são atualizados.
- `git log --oneline`: mostra o histórico resumido.

## Observações
- Pode dar conflito se eu e outro dev mudamos o mesmo trecho.
- Alguns comandos se repetem no curso de propósito, para entender o conceito em cada seção.