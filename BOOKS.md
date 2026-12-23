[Data Science Library](README.md) / **Books** · [Iwysson Nascimento](https://github.com/Iwysson)

# Technical books

**100 titles** · **10 subjects** · **15 in Portuguese** · **65 with a free reading option**

Choose a question, follow a reading path or jump to a subject. In each table, the book title opens its source. The guide links lead back to this repository.

## Four ways to start

| Focus | Reading order | Try it |
| --- | --- | --- |
| **Python and analytics** | [Think Python](https://allendowney.github.io/ThinkPython/) → [Python for Data Analysis](https://wesmckinney.com/book/) → [Think Stats](https://allendowney.github.io/ThinkStats/) | Compare paid orders before and after deduplication. |
| **Data engineering** | [Learning SQL](https://www.oreilly.com/library/view/learning-sql-3rd/9781492057604/) → [The Data Warehouse Toolkit](https://www.oreilly.com/library/view/the-data-warehouse/9781118530801/) → [Data Pipelines Pocket Reference](https://www.oreilly.com/library/view/data-pipelines-pocket/9781492087823/) | Define the grain of an order table and make a second load safe. |
| **Machine learning** | [Mathematics for Machine Learning](https://mml-book.github.io/) → [An Introduction to Statistical Learning](https://www.statlearning.com/) → [Interpretable Machine Learning](https://christophm.github.io/interpretable-ml-book/) | Compare two classifiers and explain one incorrect prediction. |
| **Reading in Portuguese** | [Ciência de Dados em R](https://curso-r.github.io/livro-material/) → [Introdução ao cálculo numérico com Python](https://repositorio.ufvjm.edu.br/items/3d5762a4-cdae-487c-b9f7-d37c63a62d5a) → [Metodologia de Pesquisa Jurimétrica](https://livro.abj.org.br/) | Explain one numerical assumption in an empirical study. |

**Practice with data** · [Open the weekly orders notebook](17-Applied-Analytics/weekly-orders.ipynb) to inspect the Python and SQL behind a small demand forecast. The example uses synthetic data.

## Browse by subject

| Subject | First question |
| --- | --- |
| [01 · Math, algorithms and optimization](#shelf-01) | What changes when a model has to satisfy a constraint? |
| [02 · Statistics and probability](#shelf-02) | How much uncertainty surrounds an estimate? |
| [03 · Python and data preparation](#shelf-03) | Can someone else repeat the transformation from raw input to clean data? |
| [04 · R and data visualization](#shelf-04) | Which chart makes the comparison easiest to read? |
| [05 · SQL and database design](#shelf-05) | What does each row mean, and which queries must stay fast? |
| [06 · Data engineering and cloud systems](#shelf-06) | Can the pipeline recover from a partial failure without duplicating data? |
| [07 · Machine learning and evaluation](#shelf-07) | Does the model improve on a credible baseline for unseen examples? |
| [08 · AI, language and computer vision](#shelf-08) | How does the representation change what a model can learn? |
| [09 · Forecasting and applied research](#shelf-09) | Which observations support a forecast, and which support a causal claim? |
| [10 · Software engineering and ML operations](#shelf-10) | What has to be tested, versioned and monitored after deployment? |

## Reading key

- **Read** links to an online text. **Download** points to a page offering a free copy. Some hosts ask for a form or offer an optional contribution.
- **Draft** identifies a free working manuscript or prepublication version that may differ from the print edition.
- **Source** leads to the book or publisher page. Full access may require a purchase or subscription. Check the listed edition.
- **PT** and **EN** refer to the linked material. Levels reflect the suggested starting point for independent study.

The version column gives the edition, year or online format for each selection. Book links lead to the original hosts. This catalogue contains no third-party book files.

<a name="shelf-01"></a>

## 01 · Math, algorithms and optimization

What changes when a model has to satisfy a constraint?

**Practice guides** · [Mathematics](01-Mathematics/) · [Optimization](14-Optimization/) · [Algorithms](15-Algorithms/)

| # | Book and version | Author or editor | Level | Access | Use it to study |
| --- | --- | --- | --- | --- | --- |
| 01 | [Active Calculus](https://activecalculus.org/single/frontmatter.html) · 2nd | Matthew Boelkins et al. | Foundations | EN · Read | Rates of change and accumulation |
| 02 | [Immersive Linear Algebra](https://immersivemath.com/ila/index.html) · v1.1 | Ström, Åström & Akenine-Möller | Foundations | EN · Read | Explore projections visually |
| 03 | [Discrete Mathematics: An Open Introduction](https://discrete.openmathbooks.org/dmoi4.html) · 4th | Oscar Levin | Foundations | EN · Read | Counting, induction and graphs |
| 04 | [Introduction to Applied Linear Algebra](https://web.stanford.edu/~boyd/vmls/) · 2018 | Boyd & Vandenberghe | Intermediate | EN · Download | Fit a least-squares model |
| 05 | [Mathematics for Machine Learning](https://mml-book.github.io/) · 2020 | Deisenroth, Faisal & Ong | Intermediate | EN · Download | Connect matrix decompositions to PCA |
| 06 | [Introdução ao cálculo numérico com Python](https://repositorio.ufvjm.edu.br/items/3d5762a4-cdae-487c-b9f7-d37c63a62d5a) · 2026 | Fonseca & Santiago | Intermediate | PT · Download | Understand numerical error |
| 07 | [Algorithms](https://jeffe.cs.illinois.edu/teaching/algorithms/) · 2019 | Jeff Erickson | Intermediate | EN · Download | Design a dynamic program |
| 08 | [Linear Algebra Done Right](https://linear.axler.net/) · 4th | Sheldon Axler | Advanced | EN · Download | Study eigenvalues and linear maps |
| 09 | [Algorithms for Optimization](https://algorithmsbook.com/optimization/) · 1st | Kochenderfer & Wheeler | Advanced | EN · Download | Compare numerical search strategies |
| 10 | [Convex Optimization](https://web.stanford.edu/~boyd/cvxbook/) · 2004 | Boyd & Vandenberghe | Advanced | EN · Download | Handle constraints and duality |

[Back to subjects](#browse-by-subject)

<a name="shelf-02"></a>

## 02 · Statistics and probability

How much uncertainty surrounds an estimate?

**Practice guides** · [Statistics and Probability](02-Statistics-and-Probability/) · [Data Science](05-Data-Science/)

| # | Book and version | Author or editor | Level | Access | Use it to study |
| --- | --- | --- | --- | --- | --- |
| 11 | [OpenIntro Statistics](https://www.openintro.org/book/os/) · 4th | Diez, Çetinkaya-Rundel & Barr | Foundations | EN · Download | Interpret confidence intervals |
| 12 | [Introduction to Modern Statistics](https://openintro-ims.netlify.app/) · 2nd | Çetinkaya-Rundel & Hardin | Foundations | EN · Read | Simulate a null distribution |
| 13 | [Statistical Thinking for the 21st Century](https://statsthinking21.github.io/statsthinking21-core-site/) · 2024 draft | Russell A. Poldrack | Foundations | EN · Draft | Separate evidence from intuition |
| 14 | [Introdução à Estatística para Ciência de Dados](https://www.casadocodigo.com.br/products/livro-estatistica-datascience) · 2024 | Escovedo, Kalinowski & Marques | Foundations | PT · Source | Explore experiments in Python and R |
| 15 | [Think Stats](https://allendowney.github.io/ThinkStats/) · 3rd | Allen B. Downey | Intermediate | EN · Read | Compare empirical distributions |
| 16 | [Practical Statistics for Data Scientists](https://www.oreilly.com/library/view/practical-statistics-for/9781492072935/) · 2nd | P. Bruce, A. Bruce & Gedeck | Intermediate | EN · Source | Plan a controlled test |
| 17 | [Introduction to Probability, Statistics, and Random Processes](https://probabilitycourse.com/) · 2014 | Hossein Pishro-Nik | Intermediate | EN · Read | Model random processes |
| 18 | [Think Bayes](https://allendowney.github.io/ThinkBayes2/) · 2nd | Allen B. Downey | Intermediate | EN · Read | Update probabilities in Python |
| 19 | [Bayes Rules!](https://www.bayesrulesbook.com/) · 2021 | Johnson, Ott & Dogucu | Intermediate | EN · Read | Build a Bayesian regression in R |
| 20 | [Bayesian Data Analysis](https://www.stat.columbia.edu/~gelman/book/) · 3rd | Gelman et al. | Advanced | EN · Download | Check hierarchical models |

[Back to subjects](#browse-by-subject)

<a name="shelf-03"></a>

## 03 · Python and data preparation

Can someone else repeat the transformation from raw input to clean data?

**Practice guides** · [Python](03-Python/) · [Data Science](05-Data-Science/)

| # | Book and version | Author or editor | Level | Access | Use it to study |
| --- | --- | --- | --- | --- | --- |
| 21 | [Introdução à Programação com Python](https://novatec.com.br/livros/introducao-python-4ed/) · 4th | Nilo Ney Coutinho Menezes | Foundations | PT · Source | Practice logic and control flow |
| 22 | [Think Python](https://allendowney.github.io/ThinkPython/) · 3rd | Allen B. Downey | Foundations | EN · Read | Break a problem into functions |
| 23 | [A Byte of Python](https://python.swaroopch.com/) · Web | Swaroop C H | Foundations | EN · Read | Learn the core language |
| 24 | [Automate the Boring Stuff with Python](https://automatetheboringstuff.com/) · 3rd | Al Sweigart | Foundations | EN · Read | Automate file processing |
| 25 | [The Big Book of Small Python Projects](https://inventwithpython.com/bigbookpython/) · 2021 | Al Sweigart | Foundations | EN · Read | Modify small working programs |
| 26 | [Beyond the Basic Stuff with Python](https://inventwithpython.com/beyond/) · 2020 | Al Sweigart | Intermediate | EN · Read | Improve code organization |
| 27 | [Pandas Python](https://www.casadocodigo.com.br/products/livro-pandas-python) · 2020 | Eduardo Corrêa | Intermediate | PT · Source | Clean tabular data |
| 28 | [Python for Data Analysis](https://wesmckinney.com/book/) · 3rd | Wes McKinney | Intermediate | EN · Read | Join and reshape tables with pandas |
| 29 | [Python Data Science Handbook](https://jakevdp.github.io/PythonDataScienceHandbook/) · 1st | Jake VanderPlas | Intermediate | EN · Read | Work with NumPy arrays |
| 30 | [Think DSP](https://greenteapress.com/wp/think-dsp/) · 1st | Allen B. Downey | Intermediate | EN · Read | Inspect signals in the frequency domain |

[Back to subjects](#browse-by-subject)

<a name="shelf-04"></a>

## 04 · R and data visualization

Which chart makes the comparison easiest to read?

**Practice guides** · [Data Science](05-Data-Science/) · [Data Visualization](12-Data-Visualization/)

| # | Book and version | Author or editor | Level | Access | Use it to study |
| --- | --- | --- | --- | --- | --- |
| 31 | [Ciência de Dados em R](https://curso-r.github.io/livro-material/) · 2022 draft | Curso-R, Damiani et al. | Foundations | PT · Draft | Prepare a first analysis in R |
| 32 | [R for Data Science](https://r4ds.hadley.nz/) · 2nd | Wickham, Çetinkaya-Rundel & Grolemund | Foundations | EN · Read | Organize tidy data |
| 33 | [Fundamentals of Data Visualization](https://clauswilke.com/dataviz/) · 2019 | Claus O. Wilke | Foundations | EN · Read | Choose scales and visual encodings |
| 34 | [Data Visualization](https://www.casadocodigo.com.br/products/livro-data-visualization) · 2024 | Ronaldo Braghittoni | Foundations | PT · Source | Present findings for a business audience |
| 35 | [R Graphics Cookbook](https://r-graphics.org/) · 2nd | Winston Chang | Intermediate | EN · Read | Adapt a chart recipe |
| 36 | [ggplot2: Elegant Graphics for Data Analysis](https://ggplot2-book.org/) · 3rd draft | Wickham, Navarro & Pedersen | Intermediate | EN · Draft | Build a chart in layers |
| 37 | [Mastering Shiny](https://mastering-shiny.org/) · 2021 | Hadley Wickham | Intermediate | EN · Read | Manage reactive dashboards |
| 38 | [Geocomputation with R](https://r.geocompx.org/) · 2nd | Lovelace, Nowosad & Muenchow | Intermediate | EN · Read | Combine spatial datasets |
| 39 | [R Packages](https://r-pkgs.org/) · 2nd | Wickham & Bryan | Intermediate | EN · Read | Package a reusable analysis |
| 40 | [Advanced R](https://adv-r.hadley.nz/) · 2nd | Hadley Wickham | Advanced | EN · Read | Reason about evaluation and environments |

[Back to subjects](#browse-by-subject)

<a name="shelf-05"></a>

## 05 · SQL and database design

What does each row mean, and which queries must stay fast?

**Practice guides** · [SQL and Databases](04-SQL-and-Databases/) · [Data Engineering](06-Data-Engineering/)

| # | Book and version | Author or editor | Level | Access | Use it to study |
| --- | --- | --- | --- | --- | --- |
| 41 | [Learning SQL](https://www.oreilly.com/library/view/learning-sql-3rd/9781492057604/) · 3rd | Alan Beaulieu | Foundations | EN · Source | Start with filtering and joins |
| 42 | [MySQL](https://www.casadocodigo.com.br/products/livro-banco-mysql) · 2018 update | Vinícius Carvalho | Foundations | PT · Source | Build and query a relational schema |
| 43 | [SQL: Uma abordagem para bancos de dados Oracle](https://www.casadocodigo.com.br/products/livro-sql-oracle) · 2014 | Eduardo Gonçalves | Foundations | PT · Source | Practice Oracle SQL |
| 44 | [Practical SQL](https://nostarch.com/practical-sql-2nd-edition) · 2nd | Anthony DeBarros | Intermediate | EN · Source | Investigate data with PostgreSQL |
| 45 | [Use The Index, Luke!](https://use-the-index-luke.com/) · Web | Markus Winand | Intermediate | EN · Read | Read an execution plan |
| 46 | [NoSQL](https://www.casadocodigo.com.br/products/livro-nosql) · 2020 update | David Paniz | Intermediate | PT · Source | Compare nonrelational stores |
| 47 | [The Data Warehouse Toolkit](https://www.oreilly.com/library/view/the-data-warehouse/9781118530801/) · 3rd | Kimball & Ross | Intermediate | EN · Source | Define fact table grain |
| 48 | [Database Internals](https://www.databass.dev/) · 2019 | Alex Petrov | Advanced | EN · Source | Compare storage engines |
| 49 | [Designing Data-Intensive Applications](https://dataintensive.net/) · 1st | Martin Kleppmann | Advanced | EN · Source | Reason about replication and consistency |
| 50 | [Data Mesh](https://www.oreilly.com/library/view/data-mesh/9781492092384/) · 2022 | Zhamak Dehghani | Advanced | EN · Source | Assign ownership of data products |

[Back to subjects](#browse-by-subject)

<a name="shelf-06"></a>

## 06 · Data engineering and cloud systems

Can the pipeline recover from a partial failure without duplicating data?

**Practice guides** · [Data Engineering](06-Data-Engineering/) · [Big Data](10-Big-Data/) · [Cloud Computing](11-Cloud-Computing/)

| # | Book and version | Author or editor | Level | Access | Use it to study |
| --- | --- | --- | --- | --- | --- |
| 51 | [Big Data](https://www.casadocodigo.com.br/products/livro-big-data) · 2016 | Rosangela Marquesone | Foundations | PT · Source | Map big data use cases |
| 52 | [Fundamentals of Data Engineering](https://www.oreilly.com/library/view/fundamentals-of-data/9781098108298/) · 2022 | Reis & Housley | Intermediate | EN · Source | Design the data lifecycle |
| 53 | [Data Pipelines Pocket Reference](https://www.oreilly.com/library/view/data-pipelines-pocket/9781492087823/) · 2021 | James Densmore | Intermediate | EN · Source | Plan incremental ingestion |
| 54 | [Data Quality Fundamentals](https://www.oreilly.com/library/view/data-quality-fundamentals/9781098112035/) · 2022 | Moses, Gavish & Vorwerck | Intermediate | EN · Source | Monitor stale and broken datasets |
| 55 | [Data Engineering with Google Cloud Platform](https://www.oreilly.com/library/view/data-engineering-with/9781800561328/) · 2022 | Adi Wijaya | Intermediate | EN · Source | Select managed cloud services |
| 56 | [Learning Spark](https://www.oreilly.com/library/view/learning-spark-2nd/9781492050032/) · 2nd | Damji, Wenig, Das & Lee | Intermediate | EN · Source | Understand distributed transformations |
| 57 | [Kafka: The Definitive Guide](https://www.oreilly.com/library/view/kafka-the-definitive/9781492043072/) · 2nd | Shapira, Palino, Sivaram & Petty | Intermediate | EN · Source | Design event producers and consumers |
| 58 | [Streaming Systems](https://www.oreilly.com/library/view/streaming-systems/9781491983867/) · 2018 | Akidau, Chernyak & Lax | Advanced | EN · Source | Handle late events and windows |
| 59 | [Site Reliability Engineering](https://sre.google/sre-book/table-of-contents/) · 2016 | Beyer et al., eds. | Advanced | EN · Read | Set service objectives |
| 60 | [The Site Reliability Workbook](https://sre.google/workbook/table-of-contents/) · 2018 | Beyer et al., eds. | Advanced | EN · Read | Practice incident response |

[Back to subjects](#browse-by-subject)

<a name="shelf-07"></a>

## 07 · Machine learning and evaluation

Does the model improve on a credible baseline for unseen examples?

**Practice guides** · [Machine Learning](07-Machine-Learning/) · [Kaggle Resources](20-Kaggle-Resources/)

| # | Book and version | Author or editor | Level | Access | Use it to study |
| --- | --- | --- | --- | --- | --- |
| 61 | [Introdução a Data Science](https://www.casadocodigo.com.br/products/livro-data-science) · 2020 | Escovedo & Koshiyama | Foundations | PT · Source | Compare learning tasks |
| 62 | [Machine Learning: Introdução à classificação](https://www.casadocodigo.com.br/products/livro-machine-learning) · 2017 | Silveira & Bullock | Foundations | PT · Source | Build a first classifier |
| 63 | [An Introduction to Statistical Learning](https://www.statlearning.com/) · Python, 2023 | James, Witten, Hastie, Tibshirani & Taylor | Intermediate | EN · Download | Choose a validation strategy |
| 64 | [Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow](https://www.oreilly.com/library/view/hands-on-machine-learning/9781098125967/) · 3rd | Aurélien Géron | Intermediate | EN · Source | Train an end-to-end pipeline |
| 65 | [Tidy Modeling with R](https://www.tmwr.org/) · 2023 web | Kuhn & Silge | Intermediate | EN · Read | Compare resampling workflows |
| 66 | [Feature Engineering and Selection](https://bookdown.org/max/FES/) · Web | Kuhn & Johnson | Intermediate | EN · Read | Test feature transformations |
| 67 | [Interpretable Machine Learning](https://christophm.github.io/interpretable-ml-book/) · 3rd | Christoph Molnar | Intermediate | EN · Read | Explain individual predictions |
| 68 | [Probabilistic Machine Learning: An Introduction](https://probml.github.io/pml-book/book1.html) · 2022 | Kevin P. Murphy | Advanced | EN · Draft | Study graphical models |
| 69 | [Probabilistic Machine Learning: Advanced Topics](https://probml.github.io/pml-book/book2.html) · 2023 | Kevin P. Murphy | Advanced | EN · Draft | Explore latent variable inference |
| 70 | [Gaussian Processes for Machine Learning](https://www.gaussianprocess.org/gpml/chapters/) · 2006 | Rasmussen & Williams | Advanced | EN · Read | Predict with kernel uncertainty |

[Back to subjects](#browse-by-subject)

<a name="shelf-08"></a>

## 08 · AI, language and computer vision

How does the representation change what a model can learn?

**Practice guides** · [Deep Learning](08-Deep-Learning/) · [Artificial Intelligence](09-Artificial-Intelligence/) · [Computer Vision](16-Computer-Vision/)

| # | Book and version | Author or editor | Level | Access | Use it to study |
| --- | --- | --- | --- | --- | --- |
| 71 | [Artificial Intelligence: Foundations of Computational Agents](https://artint.info/3e/html/ArtInt3e.html) · 3rd | Poole & Mackworth | Intermediate | EN · Read | Model search and decision problems |
| 72 | [Natural Language Processing with Python](https://www.nltk.org/book/) · Python 3 web | Bird, Klein & Loper | Intermediate | EN · Read | Explore a text corpus |
| 73 | [Dive into Deep Learning](https://d2l.ai/) · Web | Zhang, Lipton, Li & Smola | Intermediate | EN · Read | Implement neural networks |
| 74 | [Understanding Deep Learning](https://mitpress.mit.edu/9780262048644/understanding-deep-learning/) · 2023 | Simon J. D. Prince | Intermediate | EN · Source | Visualize network behavior |
| 75 | [Generative Deep Learning](https://www.oreilly.com/library/view/generative-deep-learning/9781098134174/) · 2nd | David Foster | Intermediate | EN · Source | Compare generative approaches |
| 76 | [Deep Learning](https://www.deeplearningbook.org/) · 2016 | Goodfellow, Bengio & Courville | Advanced | EN · Read | Understand training and regularization |
| 77 | [Deep Learning: Foundations and Concepts](https://www.bishopbook.com/) · 2024 | C. M. Bishop & H. Bishop | Advanced | EN · Read | Study architectures mathematically |
| 78 | [Speech and Language Processing](https://web.stanford.edu/~jurafsky/slp3/) · 3rd draft | Jurafsky & Martin | Advanced | EN · Draft | Analyze language models |
| 79 | [Computer Vision: Algorithms and Applications](https://szeliski.org/Book/) · 2nd | Richard Szeliski | Advanced | EN · Download | Connect geometry and image processing |
| 80 | [Foundations of Computer Vision](https://visionbook.mit.edu/) · 2024 | Torralba, Isola & Freeman | Advanced | EN · Read | Understand visual representations |

[Back to subjects](#browse-by-subject)

<a name="shelf-09"></a>

## 09 · Forecasting and applied research

Which observations support a forecast, and which support a causal claim?

**Practice guides** · [Time Series](13-Time-Series/) · [Applied Analytics](17-Applied-Analytics/) · [Scientific Papers](18-Scientific-Papers/) · [Theses and Dissertations](19-Theses-and-Dissertations/)

| # | Book and version | Author or editor | Level | Access | Use it to study |
| --- | --- | --- | --- | --- | --- |
| 81 | [Alfabetização de Dados](https://www.casadocodigo.com.br/products/livro-alfabetizacao-de-dados) · 2024 | Marcio Victorino | Foundations | PT · Source | Identify misleading business metrics |
| 82 | [Forecasting: Principles and Practice](https://otexts.com/fpp3/) · 3rd, R | Hyndman & Athanasopoulos | Intermediate | EN · Read | Compare seasonal baselines |
| 83 | [That’s weird! Anomaly detection using R](https://otexts.com/weird/) · Web | Rob J. Hyndman | Intermediate | EN · Read | Flag unusual observations |
| 84 | [The Effect](https://theeffectbook.net/) · Web | Nick Huntington-Klein | Intermediate | EN · Read | Specify a causal question |
| 85 | [Causal Inference: The Remix](https://mixtape.scunning.com/) · 2nd draft | Scott Cunningham | Intermediate | EN · Draft | Check research design assumptions |
| 86 | [Metodologia de Pesquisa Jurimétrica](https://livro.abj.org.br/) · 2022 | Okamoto & Trecenti | Intermediate | PT · Read | Plan an empirical legal study |
| 87 | [Think Complexity](https://greenteapress.com/wp/think-complexity-2e/) · 2nd | Allen B. Downey | Intermediate | EN · Download | Simulate interacting agents |
| 88 | [Networks, Crowds, and Markets](https://www.cs.cornell.edu/home/kleinber/networks-book/) · 2010 | Easley & Kleinberg | Intermediate | EN · Draft | Study diffusion in networks |
| 89 | [Advanced Data Analysis from an Elementary Point of View](https://www.stat.cmu.edu/~cshalizi/ADAfaEPoV/) · Draft | Cosma Rohilla Shalizi | Advanced | EN · Draft | Critique model assumptions |
| 90 | [Fairness and Machine Learning](https://fairmlbook.org/) · 2023 | Barocas, Hardt & Narayanan | Advanced | EN · Read | Evaluate group-level tradeoffs |

[Back to subjects](#browse-by-subject)

<a name="shelf-10"></a>

## 10 · Software engineering and ML operations

What has to be tested, versioned and monitored after deployment?

**Practice guides** · [Python](03-Python/) · [Data Engineering](06-Data-Engineering/) · [Machine Learning](07-Machine-Learning/) · [Cloud Computing](11-Cloud-Computing/) · [Algorithms](15-Algorithms/)

| # | Book and version | Author or editor | Level | Access | Use it to study |
| --- | --- | --- | --- | --- | --- |
| 91 | [Pro Git](https://git-scm.com/book/en/v2) · 2nd | Chacon & Straub | Foundations | EN · Read | Review and recover changes |
| 92 | [Estruturas de Dados](https://www.casadocodigo.com.br/products/livro-estruturas-de-dados) · 2024 update | Thiago Leite e Carvalho | Foundations | PT · Source | Compare common data structures |
| 93 | [Open Data Structures](https://opendatastructures.org/) · Web | Pat Morin | Intermediate | EN · Read | Analyze memory and runtime costs |
| 94 | [Software Engineering at Google](https://abseil.io/resources/swe-book) · 2020 | Winters, Manshreck & Wright, eds. | Intermediate | EN · Read | Scale code review and testing |
| 95 | [Designing Machine Learning Systems](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) · 2022 | Chip Huyen | Intermediate | EN · Source | Plan monitoring and retraining |
| 96 | [Practical MLOps](https://www.oreilly.com/library/view/practical-mlops/9781098103002/) · 2021 | Gift & Deza | Intermediate | EN · Source | Automate model delivery |
| 97 | [Building Machine Learning Pipelines](https://www.oreilly.com/library/view/building-machine-learning/9781492053187/) · 2020 | Hapke & Nelson | Intermediate | EN · Source | Validate data before training |
| 98 | [Machine Learning Design Patterns](https://www.oreilly.com/library/view/machine-learning-design/9781098115777/) · 2020 | Lakshmanan, Robinson & Munn | Advanced | EN · Source | Choose serving patterns |
| 99 | [Reliable Machine Learning](https://www.oreilly.com/library/view/reliable-machine-learning/9781098106218/) · 2022 | Chen et al. | Advanced | EN · Source | Diagnose production failures |
| 100 | [AI Engineering](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) · 2024 release | Chip Huyen | Advanced | EN · Source | Evaluate applications built on foundation models |

[Back to subjects](#browse-by-subject)

---

[Repository home](README.md) · [Scientific papers](18-Scientific-Papers/) · [Theses and dissertations](19-Theses-and-Dissertations/) · [Kaggle resources](20-Kaggle-Resources/)
