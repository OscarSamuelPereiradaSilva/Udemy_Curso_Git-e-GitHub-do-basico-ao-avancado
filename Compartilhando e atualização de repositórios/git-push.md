# git push

## O que faz
Envia os meus commits para o repositório remoto. É o caminho inverso do `pull`.

## Quando usar
Quando termino uma tarefa ou quero compartilhar uma branch com outro dev.

## Como usar

```bash
git push                            # envia a branch atual já configurada
git push origin nome-da-branch      # envia uma branch específica
git push -u origin nome-da-branch   # envia e salva o destino
```

## Exemplo prático

```bash
git checkout tela-login         # entro na minha branch
git push -u origin tela-login   # envio pela primeira vez
git push                        # nas próximas vezes basta isso
```

- `git checkout tela-login`: passo para a branch que vou enviar.
- `git push -u origin tela-login`: a branch vai para o remoto e fica ligada a ele.
- `git push`: envia os commits novos.

## Observações
- Só os commits são enviados. O que não teve `commit` fica no meu computador.
- Se o push for recusado porque o remoto tem novidades, uso `git pull` antes.