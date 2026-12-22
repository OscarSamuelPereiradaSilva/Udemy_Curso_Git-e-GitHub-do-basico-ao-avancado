# git push

## O que faz
Envia meus commits locais para o repositório remoto (GitHub), deixando-os disponíveis online.

## Como usar

```bash
git push origin main        # envia a branch main para o remoto origin
git push -u origin main     # envia e guarda a ligação; depois basta usar "git push"
git push origin nome-branch # envia outra branch
```

## Cuidados
- Só commits já feitos são enviados; alterações sem commit não vão.
- Se o remoto tiver novidades que eu não tenho, o push é recusado. Nesse caso, faço antes um `git pull`.
- Evito `git push --force`, pois sobrescreve o histórico remoto.

## O que pratiquei
Depois de fazer os commits locais, usei `git push` para enviar os arquivos de estudo ao meu repositório no GitHub.
