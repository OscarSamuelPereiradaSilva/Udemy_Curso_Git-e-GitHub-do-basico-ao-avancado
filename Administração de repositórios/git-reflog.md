# git reflog

## O que faz
Com o `git reflog` eu vejo os passos que dei no repositório, como commits, resets e até mudanças de branch.

## Quando usar
Uso quando preciso voltar a um ponto que já não aparece no `git log`, que mostra o histórico de commits.

## Como usar

```bash
git reflog                         # mostra o registro dos meus passos
git reset --hard <id_do_commit>    # volta a branch para aquele commit
```

## Exemplo prático
Voltei um commit por engano e quero recuperar.

```bash
git reflog
git reset --hard a1b2c3d
```

No `reflog` eu encontro o ID do commit que perdi (aqui, `a1b2c3d` é só um exemplo). Com o `reset`, minha branch volta para ele.

## Observações
- O `reset --hard` descarta as alterações sem commit, então confiro o `git status` antes.
- O reflog é local e expira: por padrão, em 90 dias, ou 30 dias para commits que ficaram inacessíveis.