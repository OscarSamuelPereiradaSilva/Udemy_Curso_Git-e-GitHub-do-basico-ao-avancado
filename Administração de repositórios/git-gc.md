# git gc

## O que faz
O nome vem de *garbage collector* (coletor de lixo). Com ele eu compacto os dados do Git e removo objetos antigos que não são mais necessários.

## Quando usar
Uso quando o repositório está grande ou lento. O Git também faz isso sozinho de vez em quando.

## Como usar

```bash
git gc                # limpeza e otimização normal
git gc --aggressive   # otimização mais demorada
```

## Exemplo prático
Depois de muito tempo de projeto, percebo os comandos mais lentos.

```bash
git gc
```

O Git organiza e compacta o que está guardado. Os arquivos em que estou trabalhando não mudam.

## Observações
- Objetos soltos recentes são mantidos por um tempo antes de serem excluídos.