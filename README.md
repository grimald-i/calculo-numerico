# Cálculo Numérico — Portfólio de Atividades

**Aluna:** Mariana Froes Grimaldi — RA 187574  
**Instituição:** Universidade Federal de São Paulo (UNIFESP) — Campus São José dos Campos  
**Curso:** Bacharelado Interdisciplinar em Ciência e Tecnologia (BCT)  

---

## Sobre o Repositório
Este repositório reúne as implementações computacionais, estudos teóricos e guias de referência desenvolvidos na disciplina de **Cálculo Numérico**. Todos os códigos foram elaborados em **Python** utilizando o ambiente **Google Colab** (`Jupyter Notebooks`), com foco na análise de erros numéricos, resolução de sistemas lineares e interpolação polinomial.

---

## Estrutura do Repositório

### Arquivos Principais (Raiz)
* **`Minha_Literatura_Matemática.ipynb`**: Ensaio técnico-científico que correlaciona a literatura clássica de Cálculo Numérico (Ruggiero & Lopes; Burden & Faires) com todas as práticas desenvolvidas ao longo do semestre.
* **`Stencil_Comandos_Básicos_em_Python.ipynb`**: Guia de consulta rápida com as principais funções do Python base e das bibliotecas `math`, `numpy` e `matplotlib.pyplot` aplicadas ao Cálculo Numérico.

### Pasta `atividades/`
Contém os notebooks práticos divididos por eixo temático:

| Arquivo | Tema Abordado |
| :--- | :--- |
| `atividade_prática_01.ipynb` | Aritmética de ponto flutuante, precisão de máquina (`float64`), erros absoluto/relativo e cancelamento numérico. |
| `atividade_overflow.ipynb` | Limites de representação numérica no padrão IEEE 754 (*overflow* e *underflow*). |
| `atividade_sistemas_lineares.ipynb` | Fundamentos matriciais, condicionamento e análise de sistemas lineares $Ax = b$. |
| `atividade_eliminação_gauss.ipynb` | Resolução direta de sistemas lineares via escalonamento, substituição retroativa e pivoteamento. |
| `atividade_Gauss_Seidel.ipynb` | Resolução iterativa de sistemas lineares e análise de critérios de convergência. |
| `atividade_explanatoria_interpolacao_polinomial.ipynb` | Construção de polinômios interpoladores (Vandermonde, Lagrange e Diferenças Divididas de Newton). |
| `atividade_erro_interpolação.ipynb` | Estimativa do erro de truncamento na interpolação e análise do Fenômeno de Runge. |

---

## Tecnologias e Bibliotecas Utilizadas
* **Linguagem:** Python 3
* **Ambiente:** Google Colaboratory (`.ipynb`)
* **Bibliotecas:** `NumPy`, `Matplotlib` e `Math`

---

## Como Executar
1. Clique em qualquer arquivo `.ipynb` listado acima.
2. No topo da visualização do GitHub, clique no botão **Open in Colab** para abrir e executar as células diretamente no navegador sem necessidade de instalação local.
