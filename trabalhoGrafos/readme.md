# Trabalho 1 - Teoria dos Grafos

Programa em linguagem C que lê um grafo não direcionado a partir de um arquivo texto usando lista de adjacência alocada dinamicamente e resolve os itens de 1 a 15 solicitados na disciplina.

## Arquivos do Projeto

* `pedro_sperandio_circuito_caminho.c` — Código-fonte principal.
* `t1_b1_circuito_caminho.entrada` — Arquivo de entrada no formato `V1,e1,V2`.
* `Makefile` — Regras para compilação e limpeza.

## Como Compilar e Executar

No terminal (Linux), dentro da pasta do projeto:

```bash
make
./pedro_sperandio_circuito_caminho
```

Os resultados são exibidos no terminal e salvos automaticamente no arquivo `pedro_sperandio_t1_b1_circuito_caminho.saida`.

Para remover os arquivos gerados pela compilação e execução:

```bash
make clean
```

## Funcionalidades Implementadas (Itens 1 a 15)

1. Verificação se o grafo é conexo
2. Verificação de existência de laços (loops)
3. Verificação de arestas paralelas
4. Cálculo do grau de cada vértice
5. Grau mínimo e máximo (com identificação de todos os vértices empatados)
6. Ordem do grafo
7. Verificação se é grafo simples
8. Verificação se é multigrafo
9. Verificação se é grafo completo
10. Verificação se é grafo regular
11. Listagem de todos os passeios possíveis
12. Listagem de todas as trilhas possíveis
13. Listagem de todos os circuitos possíveis
14. Listagem de todos os caminhos possíveis
15. Listagem de todos os ciclos possíveis

## Autor

* Pedro Sperandio — Engenharia de Computação (IFMS - Campus Três Lagoas)
