# Grafando

Implementações em Python de algoritmos clássicos de **Teoria dos Grafos**, aplicados a problemas reais de logística, infraestrutura e planejamento.

Projeto desenvolvido na disciplina de Teoria dos Grafos do curso de Ciência da Computação (CEUB).

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)

---

## Atividades

| Arquivo | Problema | Algoritmo | Conceitos |
|---|---|---|---|
| [`kruskal.py`](kruskal.py) | Interligar 5 escritórios com o menor custo de cabeamento | **Kruskal** | Árvore Geradora Mínima, Union-Find |
| [`dijkstra.py`](dijkstra.py) | Rota de menor custo de um centro de distribuição até 14 postos | **Dijkstra** | Caminho mínimo, fila de prioridade (`heapq`) |
| [`coloracao_grafos.py`](coloracao_grafos.py) | Agendar 6 provas finais sem conflito de alunos | **Backtracking** | Coloração de grafos, número cromático |

---

### Árvore Geradora Mínima — Kruskal

Cinco escritórios precisam ser conectados por cabos, e cada ligação possível tem um custo. O objetivo é conectar todos gastando o mínimo.

O algoritmo ordena as conexões da mais barata para a mais cara e só aceita as que não formam ciclo. Para verificar ciclos, usa a estrutura **Union-Find**.

```
Conexões escolhidas:
  Leme - Americana: R$ 1M
  Campinas - Americana: R$ 2M
  Sumaré - Hortolândia: R$ 2M
  Leme - Sumaré: R$ 5M

Custo total mínimo: R$ 10M
```

### Caminho Mínimo — Dijkstra

Uma rede logística com um centro de distribuição e 14 postos. O programa calcula a rota mais barata até cada posto e reconstrói o caminho percorrido.

Usa **lista de adjacência** e **fila de prioridade** (`heapq`), sempre expandindo o vértice mais próximo ainda não visitado.

```
Rotas de menor custo a partir da Distribuidora:

 Posto 1: custo 14 | Distribuidora -> Posto 2 -> Posto 1
 Posto 5: custo 21 | Distribuidora -> Posto 3 -> Posto 4 -> Posto 5
Posto 14: custo 21 | Distribuidora -> Posto 9 -> Posto 13 -> Posto 14
...
```

### Coloração de Grafos — Backtracking

Seis disciplinas precisam de horário para a prova final, mas disciplinas com alunos em comum não podem cair no mesmo período. Cada período é uma "cor", e disciplinas em conflito são vértices vizinhos.

O programa testa 1, 2, 3... cores com **backtracking** até encontrar a menor quantidade que funciona: o **número cromático** do grafo.

```
Número mínimo de períodos: 3

Período 1: Matemática, Física
Período 2: Português, Geografia
Período 3: História, Química
```

---

## Como executar

Não há dependências externas, apenas Python 3.

```bash
git clone https://github.com/NicolleKalinneLima/Grafando.git
cd Grafando
python kruskal.py
python dijkstra.py
python coloracao_grafos.py
```

---

## Autora

**Nicolle Kalinne** — estudante de Ciência da Computação
[LinkedIn](https://www.linkedin.com/in/nicolle-kalinne-839186306/) · [GitHub](https://github.com/NicolleKalinneLima)
