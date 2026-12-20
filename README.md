# Network Analysis: the ca-netscience co-authorship network

Group project for **Análise de Redes (Network Analysis)**, part of the **Licenciatura em Ciência de Dados (BSc in Data Science)** at **Iscte – University Institute of Lisbon** (Escola de Gestão, Departamento de Métodos Quantitativos), academic year 2026/2027.

The project has two parts:

1. **Part I: characterising a real network.** We study [ca-netscience](https://networkrepository.com/ca-netscience.php), a co-authorship network of network scientists (379 authors, 914 links) built by Newman (2006) and published in the Network Data Repository (Rossi & Ahmed, 2015).
2. **Part II: generating a synthetic network.** We test classical generative models against the real network and build our own model that reproduces its structure.

Everything is written in Python with NetworkX, and every random step uses seed 5 (our group number).

## Main findings

**Part I**
- The network is sparse (density 0.0128) but fully connected. It is a small world: average clustering is 0.741, about 52 times that of an Erdős–Rényi network with the same N and L, while the average distance is only 6.04.
- The degree distribution is long-tailed. 55% of authors have 2 to 4 co-authors, and 15 hubs have 14 to 34.
- Louvain finds 19 tightly knit research groups (Q = 0.847), with 92.1% of links falling inside a community.
- A k-core decomposition shows a core–periphery structure, with an 8-core of 9 authors who form a single clique.
- The network survives random failures well but breaks quickly under targeted attacks. It has 57 articulation points.

**Part II**
- No classical model (Erdős–Rényi, Watts–Strogatz, Barabási–Albert, Holme–Kim, Configuration Model, SBM) reproduces everything at once.
- Our final model is a **modular Holme–Kim network**. Each community starts from a clique the size of its largest real clique, then grows by preferential attachment with triadic closure until it has exactly its real number of internal links. Bridges between communities are added with probability proportional to (k+1)^1.5.
- The generated network matches N, L, density and ⟨k⟩ exactly. It is connected and comes close on heterogeneity, average distance, assortativity and modularity, and it reproduces the 8-core. Its clustering is lower than the real network's and it is more robust to attacks.

## Repository contents

| File | What it is |
|---|---|
| `Grupo5_ca-netscience.ipynb` | Commented notebook with the full analysis (Parts I and II). The ca-netscience edge list is embedded, so it runs without any external file. |
| `grupo 5.pdf` | Final report (in Portuguese). |
| `ca-netscience.mtx` | The original network (Matrix Market format). |
| `rede_final_gerada.mtx` | The synthetic network generated in Part II. |
| `figuras/` | The figures used in the report. |

## How to run

```bash
pip install networkx numpy pandas matplotlib jupyter
jupyter notebook Grupo5_ca-netscience.ipynb
```

The results in the report were produced with Python 3.13 and NetworkX 3.7. Community detection can differ slightly between NetworkX versions: for example, Louvain with seed 5 finds 18 communities on NetworkX 3.3–3.6 and 19 on 3.7.

## Authors (Group 5)

- Abdullah Badmus
- Francisco Carvalho
- Lucas Pena
- Miguel Abreu

Lecturers: Ana Catarina Nunes and Carlos Martins.

## References

- Barabási, A.-L. (2016). *Network Science*. Cambridge University Press.
- Blondel, V. D., Guillaume, J.-L., Lambiotte, R. & Lefebvre, E. (2008). Fast unfolding of communities in large networks. *J. Stat. Mech.*, P10008.
- Hagberg, A. A., Schult, D. A. & Swart, P. J. (2008). Exploring network structure, dynamics, and function using NetworkX. *Proc. SciPy 2008*, 11–15.
- Holme, P. & Kim, B. J. (2002). Growing scale-free networks with tunable clustering. *Phys. Rev. E*, 65(2), 026107.
- Menczer, F., Fortunato, S. & Davis, C. A. (2020). *A First Course in Network Science*. Cambridge University Press.
- Newman, M. E. J. (2006). Finding community structure in networks using the eigenvectors of matrices. *Phys. Rev. E*, 74, 036104.
- Rossi, R. A. & Ahmed, N. K. (2015). The Network Data Repository with Interactive Graph Analytics and Visualization. *AAAI*.
