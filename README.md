# Logic Programming Exercises

- 2559 Python programming and logic exercises in 257 notebooks, solved and explained in Spanish
- Organized by topic and ordered from easiest to hardest
- Each exercise shows the statement followed by its solution, with outputs already rendered
- Covers language fundamentals, data structures, classic algorithms (searching, sorting, arrays, graphs, backtracking, greedy, dynamic programming) and popular libraries (NumPy, pandas, Matplotlib, Flask, TensorFlow, Qiskit, LangChain...)
- Interactive Jupyter Notebook workflow
- Exercise index in [INDEX.md](INDEX.md) and a [static website](https://hectorolisan.github.io/logic-programming-exercises/) built with MkDocs

![cover](./public/cover.webp)

## Requirements

- Python 3.10 or newer
- `pip` (Python package manager)
- Internet connection for the notebooks that download data and for `29-apis-publicas`

## Installation

1. Clone the repository or download the project files.

2. Create a virtual environment:

```bash
python -m venv .venv
```

3. Activate the virtual environment:

```bash
source .venv/bin/activate     # Linux/macOS
.venv\Scripts\activate        # Windows
```

4. Install the dependencies:

```bash
pip install -r requirements.txt
```

This installs everything, including heavy packages such as TensorFlow, Qiskit and PyQt6. To study only some topics, install one profile from `requirements/` instead (each one includes `base.txt`):

| Profile | Topics |
| --- | --- |
| `requirements/base.txt` | 01–18, 27, 30–35, 37, 39 |
| `requirements/datos.txt` | 19, 20, 25, 26, 36, 38 |
| `requirements/web.txt` | 21, 24, 29 |
| `requirements/ia.txt` | 28 |
| `requirements/extra.txt` | 22, 23 |

```bash
pip install -r requirements/base.txt
```

You can also open any notebook in Google Colab with the button at the top of each page of the website, without installing anything.

## Project Structure

```
logic-programming-exercises/
├── public/
│   └── cover.webp
├── src/
│   ├── 01-tipos-datos-simples/      # Variables, operators, expressions, binary representation
│   ├── 02-cadenas/                  # Strings and string challenges (Morse, T9, spreadsheet columns, output formatting), classical ciphers, naming styles, numbers in words, justification and hyphenation
│   ├── 03-condicionales/            # if / elif / else
│   ├── 04-bucles/                   # for / while, traces, simulations, games, number series and star, number and letter patterns
│   ├── 05-listas-tuplas-conjuntos/  # Lists, tuples, sets, matrices, cellular automata, set methods and relations, binary relations
│   ├── 06-diccionarios/             # Dictionaries, collections (Counter, defaultdict, OrderedDict, deque, namedtuple), nested dictionaries
│   ├── 07-funciones/                # Functions, applications, board games (chess, checkers...) and exceptions
│   ├── 08-programacion-funcional/   # map, filter, reduce, comprehensions, async, iterators, generators, decorators, partial, itertools, coroutines, Project Euler
│   ├── 09-recursividad/             # Recursion, fractals and backtracking
│   ├── 10-modulos-estandar/         # random, datetime, re, custom modules, testing, concurrency, thread synchronization, enum, pathlib, argparse, json, logging, pickle, sockets, os/sys, math/statistics, advanced asyncio, contextlib, decimal
│   ├── 11-ficheros/                 # Text, CSV, JSON, XML, ZIP, SQLite, internet files, interpreter, One Billion Row Challenge, compression, TOML/INI, external sorting
│   ├── 12-clases-objetos/           # Classes and OOP, records, dates, video store, data structures (Fenwick, segment tree, AVL), modern Python, design patterns and SOLID, algebraic types, polynomials, abstract data types (stacks, queues, sets), descriptors and metaclasses, linked list and binary tree problems, open addressing, mergeable heaps, treap, splay, LFU
│   ├── 13-algoritmos-basicos/       # Complexity (Big O), Euclid, Union-Find, Huffman, greedy, divide and conquer, modular arithmetic and primes, special numbers and sequences, numerical methods (ODEs, interpolation, matrix factorizations), number theory, Project Euler style challenges, CPU scheduling
│   ├── 14-busqueda/                 # Linear, binary, DFS, BFS, state-space search (hill climbing, best-first, 8-puzzle), ternary, exponential, interpolation, IDA*
│   ├── 15-ordenacion/               # Bubble, selection, insertion, counting, merge, quick, heap, shell, radix, bucket, sorted, k-way merge and Timsort, cycle, pancake, patience, introsort, Ford-Johnson
│   ├── 16-arrays/                   # Boyer-Moore, missing numbers, Kadane, Floyd, Quick Select, KMP, two pointers, sliding window, prefix sums, bits, Rabin-Karp, Z, Manacher, monotonic stack, difference arrays, sparse table, bit tricks and binary codes, advanced array problems
│   ├── 17-grafos/                   # Flood fill, Lee, topological sort, Dijkstra, Bellman-Ford, Floyd-Warshall, Kruskal, Prim, A*, bipartite, SCC, bridges, Eulerian path, max flow, graph properties, bipartite matching, LCA, Borůvka, PageRank and centrality, Dinic, push-relabel, Johnson, Gale-Shapley
│   ├── 18-programacion-dinamica/    # Subset sum, knapsack, coin change, LCS, Levenshtein, LIS, rod cutting, partition, palindromes, matrix chain, grid paths, TSP, partitions and other problems, tree, digit and interval DP, regex matching, bitmask DP, tilings
│   ├── 19-numpy-pandas/             # NumPy and pandas (merge, pivot, cleaning, time series, NumPy practice, masked arrays, exploratory data analysis)
│   ├── 20-visualizacion/            # Matplotlib, seaborn, wordcloud, yfinance, bokeh, scientific plots (contours, error bars, quiver, 3D), fractals
│   ├── 21-web-y-apis/               # requests, BeautifulSoup, Flask, MongoDB (mongomock), FastAPI
│   ├── 22-librerias-cientificas/    # sympy, geopy, rdkit, simpy, scikit-image, qiskit, tensorflow
│   ├── 23-herramientas/             # cryptography, logging, schedule, pypdf, openpyxl, cffi, pyinstaller, PyQt6, pygame, streamlit, property-based testing with Hypothesis
│   ├── 24-bases-de-datos/           # SQLite and SQL, SQLAlchemy, window functions, recursive CTEs, transactions
│   ├── 25-machine-learning/         # scikit-learn: regression, classification, clustering and validation, pipelines, PCA, anomalies, neural networks and classic models from scratch
│   ├── 26-simulacion-y-probabilidad/ # Monte Carlo, random walks, Markov chains, bootstrap and Bayesian inference, metaheuristics, cellular automata, financial risk, exact probabilities
│   ├── 27-retos/                    # Katas, interview problems, puzzles, games and simulations, a task manager and simulation projects, matrices and boards
│   ├── 28-langchain/                # LangChain and LangSmith: LCEL, tools, agents, RAG from scratch, LangGraph, tracing and evaluation
│   ├── 29-apis-publicas/            # Keyless public APIs with requests: httpbin, JSONPlaceholder, PokéAPI, GitHub, Open-Meteo, World Bank, Frankfurter, Nager.Date, EMSC, Wikipedia, Open Library
│   ├── 30-geometria-computacional/  # Orientation, polygons, point in polygon, segment intersection, convex hulls, sweep lines, Welzl, rasterization, Bézier, kd-tree, quadtree
│   ├── 31-ia-clasica/               # Minimax, alpha-beta, MCTS, constraint satisfaction (AC-3), propositional logic and SAT (DPLL), bandits, Q-learning, fuzzy logic, Quine-McCluskey, dancing links
│   ├── 32-interpretes-y-compiladores/ # Lexer, recursive descent and Pratt parsers, AST, tree-walking evaluator, bytecode stack VM
│   ├── 33-estructuras-probabilisticas/ # Bloom filters, Count-Min, HyperLogLog, MinHash/LSH, reservoir sampling, skip lists, consistent hashing
│   ├── 34-algoritmos-de-cadenas/    # Tries, suffix arrays and LCP, Aho-Corasick, suffix automaton, Burrows-Wheeler, sequence alignment, Boyer-Moore, bitap, LZ77/LZ78, suffix tree
│   ├── 35-procesamiento-de-senales/ # Sampling, DFT/FFT, aliasing, windows, convolution, filters, spectrograms, DTMF with Goertzel, IIR biquads, MFCC, Walsh-Hadamard
│   ├── 36-procesamiento-de-lenguaje/ # Tokenization, n-grams, TF-IDF, language models, Naive Bayes, spelling correction, HMM and Viterbi, BPE, entropy
│   ├── 37-optimizacion/             # Gradient descent, Newton, least squares, Lagrange/KKT, linear and integer programming, simulated annealing, autodiff, Adam, ant colony, simplex
│   ├── 38-procesamiento-de-imagen/  # Convolution, filters, thresholds, morphology, dithering, Canny, Harris, Hough, textures, optical flow
│   └── 39-criptografia/             # Classical ciphers, Enigma, SHA-256, toy RSA, Diffie-Hellman, Feistel, checksums, Hamming code, Merkle trees
├── scripts/
│   ├── index.py                     # Generates INDEX.md
│   ├── statements.py                # Copies the notebooks without solutions into statements/
│   ├── check_notebooks.py           # Checks the notebook conventions without running them (CI)
│   └── mkdocs_hooks.py              # Fills the website home page with the index and groups the menu
├── docs/                            # Website home page, styles and build dependencies
├── overrides/                       # Material for MkDocs template (Colab and download buttons, credits)
├── .github/workflows/pages.yml      # Builds and publishes the website on GitHub Pages
├── .github/workflows/ci.yml         # Checks notebooks and builds the website on pull requests
├── mkdocs.yml                       # Website configuration
├── INDEX.md                         # Exercise index
├── AGENTS.md                        # Guidance for coding agents
├── requirements.txt                 # All project dependencies
├── requirements/                    # Dependency profiles by topic
├── .gitignore
├── LICENSE
└── README.md
```

Topic folders hold one or more notebooks numbered by difficulty (`01-basico`, `02-intermedio`, `03-avanzado`...) followed by notebooks with questions, traces and variants. Algorithm folders hold one notebook per algorithm, also ordered by difficulty.

### Dependencies

- `ipykernel`: Runs the notebooks with the virtual environment
- `pytest`, `hypothesis`: Testing exercises and property-based testing
- `matplotlib`, `seaborn`, `bokeh`, `wordcloud`: Charts and visualizations
- `numpy`, `pandas`, `sympy`, `simpy`, `scikit-image`, `geopy`, `rdkit`: Scientific computing
- `tensorflow`, `qiskit`, `qiskit-aer`: Neural networks and quantum computing (simulated)
- `requests`, `beautifulsoup4`, `lxml`, `yfinance`, `statsbombpy`: Web requests, scraping and online data
- `flask`, `fastapi`, `httpx`, `pymongo`, `mongomock`, `streamlit`: Web applications, APIs and dashboards
- `sqlalchemy`: Databases
- `scikit-learn`: Machine learning
- `langchain`, `langchain-text-splitters`, `langgraph`, `langsmith`: LLM applications, agents, RAG, tracing and evaluation (local deterministic models, no API keys needed)
- `cryptography`, `pypdf`, `openpyxl`, `schedule`: Security and automation
- `cffi`, `ziglang`: Calling C code (`ziglang` provides the C compiler)
- `pyinstaller`, `PyQt6`, `pygame`, `Pillow`: Executables, desktop interfaces and games

## Usage

1. Open any notebook in VS Code or Jupyter:

```bash
jupyter notebook src/01-tipos-datos-simples/01-basico.ipynb
```

2. Run the cells sequentially. Keep in mind that:
   - Some exercises ask for keyboard input with `input()`.
   - Some notebooks download data from the internet. The `29-apis-publicas` notebooks call live public APIs that need no API key: their saved outputs are a snapshot of the day they were run.
   - Files generated by the notebooks are saved next to them and ignored by Git (only `.ipynb` files are versioned in `src`).
   - Training the neural network (`22-librerias-cientificas/02-redes-neuronales`) and building executables (`23-herramientas`) take a few minutes.
   - Desktop programs (PyQt6, pygame) and web apps (Flask, Streamlit, Bokeh) are saved as scripts and tested without opening windows or servers; run them from the terminal to try them.

3. Practice without solutions: generate copies of the notebooks with only the statements (saved in `statements/`, ignored by Git):

```bash
python scripts/statements.py
```

4. Regenerate the exercise index after adding or renaming notebooks:

```bash
python scripts/index.py
```

5. Build the website (notebooks are not executed again, the saved outputs are used):

```bash
pip install -r docs/requirements.txt
mkdocs build
```

Pull requests run `python scripts/check_notebooks.py` and `mkdocs build --strict` through `.github/workflows/ci.yml`. Every push to `main` publishes it on GitHub Pages through `.github/workflows/pages.yml` (set **Settings → Pages → Source** to **GitHub Actions** in the repository).

## Sources

The statements are adapted and translated from:

- [Ejercicios de Programación con Python](https://aprendeconalf.es/python-ejercicios/), Alfredo Sánchez Alberca ([CC BY-NC-SA 3.0 ES](https://creativecommons.org/licenses/by-nc-sa/3.0/es/)). Data files are downloaded from the author's repository.
- *Introducción a la Programación con Python*, Andrés Marzal and Isabel Gracia (all 484 exercises, adapted from Python 2 and the PythonG environment to Python 3 and Matplotlib)
- [Top 50 Ejemplos y Ejercicios](https://ellibrodepython.com/ejemplos-ejercicios-python), El Libro De Python
- [30 Days Of Python](https://github.com/Asabeneh/30-Days-Of-Python), Asabeneh Yetayeh. Data files are downloaded from its repository.
- Classic algorithms list (arrays, basics, searching, sorting and graphs)
- [retosdeprogramacion.com](https://retosdeprogramacion.com/ejercicios) (exercises, roadmap and mini challenges), Brais Moure (MoureDev); [PYnative Python exercises](https://pynative.com/python-exercises-with-solutions/) and [pattern programs](https://pynative.com/print-pattern-python-examples/); [star pattern programs](https://learn.modernagecoders.com/blog/star-pattern-programs-in-python), Modern Age Coders; [Python exercises for beginners](https://machinelearningplus.com/python/python-exercises-beginner/), Machine Learning Plus; and [50 ejemplos de Python](https://github.com/ellibrodepython/50-ejemplos-python), El Libro De Python. Only the ideas are taken: statements and data are written from scratch
- *Python para todos*, Raúl González Duque ([CC BY 2.5 ES](https://creativecommons.org/licenses/by/2.5/es/)): topics for serialization, sockets and thread synchronization
- *Ejercicios de programación con Python* (book, [CC BY-NC-SA 2.5 ES](https://creativecommons.org/licenses/by-nc-sa/2.5/es/)) and its [code repository](https://github.com/jaalonso/Ejercicios-Python) (GPL-3.0), José A. Alonso Jiménez, and [Edabit Python challenges](https://edabit.com/es/challenges/python3): only the ideas are taken; statements, data and solutions are written from scratch
- [Curso de Python científico](https://github.com/hmedrano/curso-python-cientifico), Favio Medrano (MIT), and [Project Pythia AtmosCol-2023](https://projectpythia.org/AtmosCol-2023/) (Apache-2.0): NumPy, pandas and scientific plotting techniques with generated data
- Kaggle notebooks [Ejercicios pandas](https://www.kaggle.com/code/gastonocana/ejercicios-pandas) and [Análisis exploratorio de datos con Python](https://www.kaggle.com/code/abonaplata/analisis-exploratorio-de-datos-con-python) (after Pedro Marcelino's House Prices EDA). The EDA notebook downloads the [Ames Housing dataset](https://jse.amstat.org/v19n3/decock.pdf) by Dean De Cock (*Journal of Statistics Education*, 2011)
- [TheAlgorithms/Python](https://github.com/TheAlgorithms/Python) (MIT): only the ideas are taken; statements, data and solutions are written from scratch
- [LangChain documentation](https://docs.langchain.com/) and [RAG From Scratch](https://github.com/langchain-ai/rag-from-scratch), LangChain (the RAG notebooks follow its parts 1 to 18)

All solutions are original.

## License

This project is licensed under the [CC BY-NC-SA 3.0 ES License](LICENSE), the same license as the [Ejercicios de Programación con Python](https://aprendeconalf.es/python-ejercicios/) statements it adapts ([legal code](https://creativecommons.org/licenses/by-nc-sa/3.0/es/legalcode.es)).

---

Developed by Héctor Olivares Sánchez.
