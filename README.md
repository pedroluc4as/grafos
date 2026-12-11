# 🕸️ Grafos

Repositório dedicado às implementações, algoritmos e trabalhos desenvolvidos na disciplina de **Grafos** do curso de **Engenharia da Computação** no **IFMS** (Campus Três Lagoas — Semestre 2026-2).

> *"O coração do homem planeja o seu caminho, mas o Senhor lhe dirige os passos." - Provérbios 16:9*

**👨‍🎓 Aluno:** Pedro Lucas Lima Sperandio  
**👨‍🏫 Professor:** Hiroshi Nakamura  
**🦊 Repositório:** GitLab (`@hiroshi_nakamura`)

---

## 🚀 Trabalhos e Implementações

### 🔹 Circuito e Caminho (`t1_b1_circuito_caminho`)

* **Código-fonte:** `pedro_sperandio_circuito_caminho.c`
* **Arquivo de entrada:** `t1_b1_circuito_caminho.entrada` (formato `V1,e1,V2`)
* **Arquivo de saída:** `pedro_sperandio_t1_b1_circuito_caminho.saida`
* **Descrição:** Implementação em **C puro** (utilizando exclusivamente a biblioteca padrão) de uma **Lista de Adjacência dinâmica**, construída com alocação dinâmica de memória, ponteiro de ponteiro e lista encadeada de ponteiros (sem alocação estática). O programa processa o grafo de entrada e executa 15 rotinas modulares divididas em:
  * **Propriedades Estruturais (Itens 1 a 3):** Verificação de conexidade, detecção de laços (*loops*) e identificação de arestas paralelas.
  * **Graus e Ordem (Itens 4 a 6):** Cálculo do grau de cada vértice, identificação dos graus mínimo e máximo (listando repetições e identificadores dos vértices) e cálculo da ordem do grafo.
  * **Classificação do Grafo (Itens 7 a 10):** Verificação de grafo simples, multigrafo, grafo completo e grafo regular.
  * **Percursos e Enumeração (Itens 11 a 15):** Busca e impressão de todos os **passeios**, **trilhas**, **circuitos**, **caminhos** e **ciclos** possíveis.
* **Como compilar e executar:**
  ```bash
  make all
  ./pedro_sperandio_circuito_caminho
  ```
* **Limpeza dos binários:**
  ```bash
  make clean
  ```

---

## 📏 Padrões de Código da Disciplina

Todos os códigos deste repositório seguem rigorosamente as diretrizes estabelecidas para a unidade curricular:

* **Ambiente Alvo:** Debian GNU/Linux (arquitetura Intel x86-64).
* **Automação:** `Makefile` obrigatório contendo os alvos padrão `all` e `clean`.
* **Codificação e Formatação:** Estritamente **ASCII** (incluindo comentários), indentação de **2 espaços** (`0x20`) por nível hierárquico e proibição de tabulações (`0x09`) nos arquivos-fonte.
* **Convenções em C/C++:** Identificadores (funções e variáveis) em **Português Brasileiro**, tipo de retorno na linha anterior ao nome da função e ausência de `typedef` e `goto`.
* **Nomenclatura:** Arquivos nomeados no padrão `pedro_sperandio_<assunto>.<ext>` utilizando apenas caracteres ASCII minúsculos, dígitos e sublinhado.

---

## ⚙️ Tecnologias e Ferramentas

* **Linguagens:** C (`.c`), C++ (`.C`) e Assembly AT&T (`.s`)
* **Compiladores:** `gcc`, `g++` e `as` (GNU Toolchain)
* **Build & Versionamento:** GNU Make e GitLab
