[Library](../README.md) · [Books](../BOOKS.md) · [Reading guide](README.md)

# Scientific papers

**50 papers · 10 subjects · 1908–2025**  
Curated by [Iwysson Nascimento](https://github.com/Iwysson)

Start with a practical question. Each paper has a short technical note and a proposed experiment. The experiments are study prompts, separate from the authors’ reported findings.

## Reading paths

| Question | Papers in reading order |
| --- | --- |
| Can I trust a demand forecast? | [Error measures](#paper-39) → [Seasonality](#paper-40) → [Probabilistic forecasts](#paper-42) → [Model cards](#paper-49) |
| How do I stop a reporting pipeline from changing past totals? | [Relational design](#paper-21) → [Table versions](#paper-22) → [Late events](#paper-23) → [Data documentation](#paper-50) |
| Does a competition model generalize? | [Lasso](#paper-05) → [Random forests](#paper-01) → [CatBoost](#paper-08) → [Calibration](#paper-06) |
| What changes when an assistant uses external sources? | [Attention](#paper-15) → [Few-shot learning](#paper-18) → [Retrieval](#paper-17) → [Adaptation](#paper-19) |

**Try the first path** · Open the [weekly orders notebook](../17-Applied-Analytics/weekly-orders.ipynb). Recalculate forecast error for weeks 4–8 using only earlier observations to set the scale. Then write a model card explaining why five synthetic test weeks cannot establish production reliability.

## Subject index

| Subject | Papers | Reading question |
| --- | ---: | --- |
| [Machine learning](#topic-01) | 8 | Which predictions can a decision maker trust? |
| [Deep learning](#topic-02) | 6 | How do architecture and normalization change training? |
| [Generative AI and language models](#topic-03) | 6 | Which parts of the model or its context should change? |
| [Data engineering](#topic-04) | 5 | How do storage and processing decisions affect correctness? |
| [Statistics and probability](#topic-05) | 5 | Which assumptions turn a numerical comparison into credible evidence? |
| [Optimization](#topic-06) | 4 | What information can the optimizer use, and what does each step cost? |
| [Computer vision](#topic-07) | 4 | Which visual task and evaluation unit match the actual decision? |
| [Time series and forecasting](#topic-08) | 4 | Which errors matter at the horizon where a decision is made? |
| [Big data and distributed systems](#topic-09) | 4 | How do data placement, retries and skew change performance? |
| [MLOps and software engineering](#topic-10) | 4 | What evidence should accompany a model when it leaves a notebook? |

**Citation key** · The year identifies the cited journal or conference version where available. An **arXiv DOI** identifies a repository record, whose date may differ. For records without a confirmed DOI, the journal or conference page is linked instead. Long author lists are shortened to the lead author and *et al.* Full text availability varies by source.

<a name="topic-01"></a>

## 01 · Machine learning

[Practice guide](../07-Machine-Learning/) · [All subjects](#subject-index)

<a name="paper-01"></a>

### 01 · Random Forests

Leo Breiman · **2001** · *Machine Learning*  
[DOI · 10.1023/A:1010933404324](https://doi.org/10.1023/A:1010933404324)

A forest aggregates randomized trees. Sampling candidate features at each split can reduce correlation among trees and improve the ensemble.

**Try it** — Predict late deliveries. Vary the feature subset size and compare out-of-bag error with error on a later month.

<a name="paper-02"></a>

### 02 · Support-Vector Networks

Corinna Cortes and Vladimir Vapnik · **1995** · *Machine Learning*  
[DOI · 10.1007/BF00994018](https://doi.org/10.1007/BF00994018)

A soft margin balances a wide separating boundary against training violations. A kernel lets the classifier represent a nonlinear boundary.

**Try it** — Fit linear and radial kernels to standardized equipment readings. Compare recall on machines excluded from training.

<a name="paper-03"></a>

### 03 · Greedy Function Approximation: A Gradient Boosting Machine

Jerome H. Friedman · **2001** · *The Annals of Statistics*  
[DOI · 10.1214/aos/1013203451](https://doi.org/10.1214/aos/1013203451)

Each new learner approximates the negative gradient of a chosen loss. The resulting sequence of small updates builds an additive predictor.

**Try it** — Fit a demand model with two learning rates. Plot validation error by iteration and choose an early stopping point.

<a name="paper-04"></a>

### 04 · XGBoost: A Scalable Tree Boosting System

Tianqi Chen and Carlos Guestrin · **2016** · *ACM KDD*  
[DOI · 10.1145/2939672.2939785](https://doi.org/10.1145/2939672.2939785) · [Preprint](https://arxiv.org/abs/1603.02754)

Regularized tree boosting combines a second-order loss approximation with efficient split search and explicit handling of sparse inputs.

**Try it** — Benchmark a sparse sales table against a linear baseline. Record memory, training time and held-out mean absolute error.

<a name="paper-05"></a>

### 05 · Regression Shrinkage and Selection Via the Lasso

Robert Tibshirani · **1996** · *Journal of the Royal Statistical Society, Series B*  
[DOI · 10.1111/j.2517-6161.1996.tb02080.x](https://doi.org/10.1111/j.2517-6161.1996.tb02080.x)

An absolute-value constraint can shrink regression coefficients exactly to zero. The resulting sparse model selects variables while fitting the response.

**Try it** — Fit standardized predictors inside each fold. Track how often the same sensors survive selection when readings are correlated.

<a name="paper-06"></a>

### 06 · On Calibration of Modern Neural Networks

Chuan Guo, Geoff Pleiss, Yu Sun and Kilian Q. Weinberger · **2017** · *ICML · PMLR 70*  
[arXiv DOI · 10.48550/arXiv.1706.04599](https://doi.org/10.48550/arXiv.1706.04599) · [Proceedings](https://proceedings.mlr.press/v70/guo17a)

A classifier can rank examples well while assigning overly confident probabilities. Temperature scaling fits a single value to logits on a calibration set.

**Try it** — Keep separate training, calibration and test sets. Compare reliability plots and log loss before and after calibration.

<a name="paper-07"></a>

### 07 · SMOTE: Synthetic Minority Over-sampling Technique

Nitesh V. Chawla, Kevin W. Bowyer, Lawrence O. Hall and W. Philip Kegelmeyer · **2002** · *Journal of Artificial Intelligence Research*  
[DOI · 10.1613/jair.953](https://doi.org/10.1613/jair.953) · [Preprint](https://arxiv.org/abs/1106.1813)

Interpolation between neighboring minority examples creates synthetic training observations. The geometry of the chosen feature space affects their plausibility.

**Try it** — For rare equipment failures, resample only inside each training fold. Compare precision and recall with class weighting at the original test prevalence.

<a name="paper-08"></a>

### 08 · CatBoost: unbiased boosting with categorical features

Liudmila Prokhorenkova, Gleb Gusev, Aleksandr Vorobev, Anna Veronika Dorogush and Andrey Gulin · **2018** · *NeurIPS*  
[arXiv DOI · 10.48550/arXiv.1706.09516](https://doi.org/10.48550/arXiv.1706.09516) · [Proceedings](https://proceedings.neurips.cc/paper_files/paper/2018/hash/14491b756b3a51daac41c24863285549-Abstract.html)

Ordered target statistics and ordered boosting limit how much a training example can influence its own representation and prediction.

**Try it** — Compare CatBoost with one-hot encoding for product categories. Report errors separately for common and previously unseen categories.

[Back to subject index](#subject-index)

---

<a name="topic-02"></a>

## 02 · Deep learning

[Practice guide](../08-Deep-Learning/) · [All subjects](#subject-index)

<a name="paper-09"></a>

### 09 · Learning representations by back-propagating errors

David E. Rumelhart, Geoffrey E. Hinton and Ronald J. Williams · **1986** · *Nature*  
[DOI · 10.1038/323533a0](https://doi.org/10.1038/323533a0)

The chain rule propagates output error through hidden layers. Weight updates can then shape internal representations that support the task.

**Try it** — Implement a two-layer network on XOR. Compare an analytic gradient against a centered finite difference for one weight.

<a name="paper-10"></a>

### 10 · Long Short-Term Memory

Sepp Hochreiter and Jürgen Schmidhuber · **1997** · *Neural Computation*  
[DOI · 10.1162/neco.1997.9.8.1735](https://doi.org/10.1162/neco.1997.9.8.1735)

The original LSTM uses memory cells and learned gates to preserve an error signal over long sequences. The design addresses delayed dependencies.

**Try it** — Train a recurrent network and an LSTM on a delayed-copy task. Increase the delay while holding the sample size fixed.

<a name="paper-11"></a>

### 11 · Dropout: A Simple Way to Prevent Neural Networks from Overfitting

Nitish Srivastava, Geoffrey Hinton, Alex Krizhevsky, Ilya Sutskever and Ruslan Salakhutdinov · **2014** · *Journal of Machine Learning Research*  
[Journal](https://www.jmlr.org/papers/v15/srivastava14a.html)

Randomly dropping units during training discourages reliance on particular combinations of activations. Inference approximates an ensemble of subnetworks.

**Try it** — Compare three dropout rates over repeated seeds. Track both validation loss and the gap between training and validation performance.

<a name="paper-12"></a>

### 12 · Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift

Sergey Ioffe and Christian Szegedy · **2015** · *ICML · PMLR 37*  
[arXiv DOI · 10.48550/arXiv.1502.03167](https://doi.org/10.48550/arXiv.1502.03167) · [Proceedings](https://proceedings.mlr.press/v37/ioffe15)

The layer normalizes activations using mini-batch statistics and learns a scale and shift. Training and inference typically use different statistics.

**Try it** — Compare two batch sizes and verify that inference uses evaluation mode. Record sensitivity to the composition of a batch.

<a name="paper-13"></a>

### 13 · Deep learning

Yann LeCun, Yoshua Bengio and Geoffrey Hinton · **2015** · *Nature · Review*  
[DOI · 10.1038/nature14539](https://doi.org/10.1038/nature14539)

This review connects representation learning, backpropagation and architectures designed for spatial or sequential structure.

**Try it** — Choose an industrial inspection task. Write down which features a conventional pipeline would engineer and which layers could learn them.

<a name="paper-14"></a>

### 14 · Layer Normalization

Jimmy Lei Ba, Jamie Ryan Kiros and Geoffrey E. Hinton · **2016** · *arXiv · Preprint*  
[arXiv DOI · 10.48550/arXiv.1607.06450](https://doi.org/10.48550/arXiv.1607.06450) · [Preprint](https://arxiv.org/abs/1607.06450)

Normalization uses features within one example rather than aggregating observations across a batch. This is useful when batch statistics are unstable.

**Try it** — Run one sequence alone and alongside unrelated sequences. Check that its layer-normalized output is unchanged under fixed parameters.

[Back to subject index](#subject-index)

---

<a name="topic-03"></a>

## 03 · Generative AI and language models

[Practice guide](../09-Artificial-Intelligence/) · [All subjects](#subject-index)

<a name="paper-15"></a>

### 15 · Attention Is All You Need

Ashish Vaswani et al. · **2017** · *NeurIPS*  
[arXiv DOI · 10.48550/arXiv.1706.03762](https://doi.org/10.48550/arXiv.1706.03762) · [Preprint](https://arxiv.org/abs/1706.03762)

Multi-head attention mixes information across tokens while positional encodings represent order. The Transformer removes recurrence from its main sequence-processing layers.

**Try it** — Implement scaled dot-product attention for four tokens. Inspect row sums and check that a causal mask prevents access to later positions.

<a name="paper-16"></a>

### 16 · BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding

Jacob Devlin, Ming-Wei Chang, Kenton Lee and Kristina Toutanova · **2019** · *NAACL-HLT*  
[DOI · 10.18653/v1/N19-1423](https://doi.org/10.18653/v1/N19-1423) · [Proceedings](https://aclanthology.org/N19-1423/)

Masked-token training gives the encoder context from both sides. Fine-tuning adapts its representations to downstream language understanding tasks.

**Try it** — Compare a text classifier built on BERT with a TF-IDF baseline. Split by customer to avoid near-duplicate requests across folds.

<a name="paper-17"></a>

### 17 · Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks

Patrick Lewis et al. · **2020** · *NeurIPS*  
[arXiv DOI · 10.48550/arXiv.2005.11401](https://doi.org/10.48550/arXiv.2005.11401) · [Preprint](https://arxiv.org/abs/2005.11401)

A learned retriever selects passages from an external index. The generator conditions on these passages, allowing the knowledge source to change independently.

**Try it** — Build questions from public technical manuals. Measure passage recall and answer support separately to locate the source of mistakes.

<a name="paper-18"></a>

### 18 · Language Models are Few-Shot Learners

Tom B. Brown et al. · **2020** · *NeurIPS*  
[arXiv DOI · 10.48550/arXiv.2005.14165](https://doi.org/10.48550/arXiv.2005.14165) · [Preprint](https://arxiv.org/abs/2005.14165)

The study examines how examples in a prompt can specify tasks without gradient updates. Results vary by task, scale and prompt format.

**Try it** — Compare zero, one and five examples for tagging product descriptions. Repeat with different example orders and a fixed evaluation set.

<a name="paper-19"></a>

### 19 · LoRA: Low-Rank Adaptation of Large Language Models

Edward J. Hu et al. · **2022** · *ICLR*  
[arXiv DOI · 10.48550/arXiv.2106.09685](https://doi.org/10.48550/arXiv.2106.09685) · [Preprint](https://arxiv.org/abs/2106.09685)

Low-rank trainable matrices represent weight updates while the base model stays frozen. The chosen rank controls the size of the adaptation.

**Try it** — Compare two adapter ranks on public text. Record trainable parameter count, peak memory and macro F1 under an equal training budget.

<a name="paper-20"></a>

### 20 · DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning

Daya Guo et al. · **2025** · *Nature*  
[DOI · 10.1038/s41586-025-09422-z](https://doi.org/10.1038/s41586-025-09422-z) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/40962978/)

The study examines how reinforcement learning with verifiable rewards shapes reasoning behavior. It also discusses how additional training stages affect usability.

**Try it** — Evaluate model outputs on arithmetic tasks with known answers. Report exact accuracy, answer length and failure modes separately.

[Back to subject index](#subject-index)

---

<a name="topic-04"></a>

## 04 · Data engineering

[Practice guide](../06-Data-Engineering/) · [All subjects](#subject-index)

<a name="paper-21"></a>

### 21 · A Relational Model of Data for Large Shared Data Banks

Edgar F. Codd · **1970** · *Communications of the ACM*  
[DOI · 10.1145/362384.362685](https://doi.org/10.1145/362384.362685)

Relations separate the logical description of data from physical access paths. This lets queries describe relationships without prescribing a storage layout.

**Try it** — Separate order headers and line items. Reconcile revenue before and after a join to detect repeated order totals.

<a name="paper-22"></a>

### 22 · Delta Lake: High-Performance ACID Table Storage over Cloud Object Stores

Michael Armbrust et al. · **2020** · *Proceedings of the VLDB Endowment*  
[DOI · 10.14778/3415478.3415560](https://doi.org/10.14778/3415478.3415560) · [PDF](https://www.vldb.org/pvldb/vol13/p3411-armbrust.pdf)

A transaction log records table changes over object storage. Readers can reconstruct a consistent snapshot and select earlier versions.

**Try it** — Load two synthetic daily partitions and correct one value. Query both versions and reconcile the difference with the correction.

<a name="paper-23"></a>

### 23 · The Dataflow Model: A Practical Approach to Balancing Correctness, Latency, and Cost in Massive-Scale, Unbounded, Out-of-Order Data Processing

Tyler Akidau et al. · **2015** · *Proceedings of the VLDB Endowment*  
[DOI · 10.14778/2824032.2824076](https://doi.org/10.14778/2824032.2824076) · [Google Research](https://research.google/pubs/the-dataflow-model-a-practical-approach-to-balancing-correctness-latency-and-cost-in-massive-scale-unbounded-out-of-order-data-processing/)

The model separates event time from processing time. Windows, triggers and updates determine when an aggregate appears and how late records revise it.

**Try it** — Replay meter readings with a ten-minute delay. Compare the first hourly total with the corrected total after late readings arrive.

<a name="paper-24"></a>

### 24 · Spanner: Google’s Globally Distributed Database

James C. Corbett et al. · **2013** · *ACM Transactions on Computer Systems*  
[DOI · 10.1145/2491245](https://doi.org/10.1145/2491245)

The system combines synchronous replication and distributed transactions with a time API that exposes uncertainty. Commit waiting helps preserve external consistency.

**Try it** — Sketch a stock transfer across two regions. State which balances a read taken after the confirmed transfer may observe.

<a name="paper-25"></a>

### 25 · Dremel: Interactive Analysis of Web-Scale Datasets

Sergey Melnik et al. · **2010** · *Proceedings of the VLDB Endowment*  
[DOI · 10.14778/1920841.1920886](https://doi.org/10.14778/1920841.1920886)

Columnar encoding of nested records and a multilevel execution tree reduce the work required for selective analytical queries.

**Try it** — Aggregate one field of a wide event table. Compare bytes scanned for a narrow projection and a query that genuinely consumes every column.

[Back to subject index](#subject-index)

---

<a name="topic-05"></a>

## 05 · Statistics and probability

[Practice guide](../02-Statistics-and-Probability/) · [All subjects](#subject-index)

<a name="paper-26"></a>

### 26 · Controlling the False Discovery Rate: A Practical and Powerful Approach to Multiple Testing

Yoav Benjamini and Yosef Hochberg · **1995** · *Journal of the Royal Statistical Society, Series B*  
[DOI · 10.1111/j.2517-6161.1995.tb02031.x](https://doi.org/10.1111/j.2517-6161.1995.tb02031.x)

A step-up rule compares ordered p-values with rank-dependent thresholds. Under the paper’s independence assumptions, it controls the expected proportion of false discoveries among rejections.

**Try it** — Simulate 100 independent tests with known true and false nulls. Compare the average false discovery proportion with unadjusted testing.

<a name="paper-27"></a>

### 27 · Bootstrap Methods: Another Look at the Jackknife

Bradley Efron · **1979** · *The Annals of Statistics*  
[DOI · 10.1214/aos/1176344552](https://doi.org/10.1214/aos/1176344552)

Resampling an empirical distribution approximates the sampling behavior of a statistic. The choice of resampling unit determines which dependencies are preserved.

**Try it** — Estimate uncertainty around median repair time. Compare resampling individual jobs with resampling entire workshops when jobs share local conditions.

<a name="paper-28"></a>

### 28 · The Interpretation of Interaction in Contingency Tables

E. H. Simpson · **1951** · *Journal of the Royal Statistical Society, Series B*  
[DOI · 10.1111/j.2517-6161.1951.tb00088.x](https://doi.org/10.1111/j.2517-6161.1951.tb00088.x)

Combining strata in a contingency table can obscure or reverse conditional associations. Interpretation depends on what the grouping variable represents.

**Try it** — Compare return rates for two vendors overall and within product categories. Reweight both vendors to a common category mix.

<a name="paper-29"></a>

### 29 · The Probable Error of a Mean

Student (William Sealy Gosset) · **1908** · *Biometrika*  
[DOI · 10.1093/biomet/6.1.1](https://doi.org/10.1093/biomet/6.1.1)

When independent normal observations have unknown variance, estimating the standard deviation adds uncertainty. Student’s result gives the small-sample reference distribution.

**Try it** — Simulate eight normal measurements repeatedly. Compare empirical coverage of intervals based on a normal critical value and a t critical value.

<a name="paper-30"></a>

### 30 · Inference and Missing Data

Donald B. Rubin · **1976** · *Biometrika*  
[DOI · 10.1093/biomet/63.3.581](https://doi.org/10.1093/biomet/63.3.581)

The paper specifies conditions under which likelihood-based inference can ignore the missingness mechanism. Missing at random is a conditional assumption about unobserved values.

**Try it** — Remove sensor readings first at random and then preferentially during high loads. Compare estimated means with the complete simulated record.

[Back to subject index](#subject-index)

---

<a name="topic-06"></a>

## 06 · Optimization

[Practice guide](../14-Optimization/) · [All subjects](#subject-index)

<a name="paper-31"></a>

### 31 · A Simplex Method for Function Minimization

J. A. Nelder and R. Mead · **1965** · *The Computer Journal*  
[DOI · 10.1093/comjnl/7.4.308](https://doi.org/10.1093/comjnl/7.4.308)

A simplex moves through parameter space using function values at its vertices. Reflection, expansion and contraction permit search without derivatives.

**Try it** — Fit two parameters of a simulated production-cost curve from three starting simplexes. Count objective evaluations and compare final costs.

<a name="paper-32"></a>

### 32 · On the Limited Memory BFGS Method for Large Scale Optimization

Dong C. Liu and Jorge Nocedal · **1989** · *Mathematical Programming*  
[DOI · 10.1007/BF01589116](https://doi.org/10.1007/BF01589116)

L-BFGS stores a short history of parameter and gradient changes. It approximates curvature without allocating a full dense inverse-Hessian matrix.

**Try it** — Compare memory use and time to a fixed gradient tolerance on a large logistic regression as the history length changes.

<a name="paper-33"></a>

### 33 · Adam: A Method for Stochastic Optimization

Diederik P. Kingma and Jimmy Ba · **2015** · *ICLR*  
[arXiv DOI · 10.48550/arXiv.1412.6980](https://doi.org/10.48550/arXiv.1412.6980) · [Preprint](https://arxiv.org/abs/1412.6980)

Adam combines exponential averages of gradients and squared gradients with bias correction to scale each parameter update.

**Try it** — Compare Adam with momentum SGD under equal update budgets. Tune learning rates separately and report variation across random seeds.

<a name="paper-34"></a>

### 34 · Adaptive Subgradient Methods for Online Learning and Stochastic Optimization

John Duchi, Elad Hazan and Yoram Singer · **2011** · *Journal of Machine Learning Research*  
[Journal](https://jmlr.org/papers/v12/duchi11a.html)

Accumulated gradient information changes the geometry of the update. A diagonal variant gives relatively larger steps to infrequently updated coordinates.

**Try it** — Train a sparse text classifier. Compare learning curves for examples with rare and frequent terms under AdaGrad and fixed-step SGD.

[Back to subject index](#subject-index)

---

<a name="topic-07"></a>

## 07 · Computer vision

[Practice guide](../16-Computer-Vision/) · [All subjects](#subject-index)

<a name="paper-35"></a>

### 35 · U-Net: Convolutional Networks for Biomedical Image Segmentation

Olaf Ronneberger, Philipp Fischer and Thomas Brox · **2015** · *MICCAI*  
[DOI · 10.1007/978-3-319-24574-4_28](https://doi.org/10.1007/978-3-319-24574-4_28) · [Preprint](https://arxiv.org/abs/1505.04597)

The contracting path captures context. Connections to the expanding path restore spatial detail for pixel-level segmentation.

**Try it** — Segment surface defects in manufactured parts. Split by physical item and compare intersection over union with and without skip connections.

<a name="paper-36"></a>

### 36 · Deep Residual Learning for Image Recognition

Kaiming He, Xiangyu Zhang, Shaoqing Ren and Jian Sun · **2016** · *IEEE CVPR*  
[DOI · 10.1109/CVPR.2016.90](https://doi.org/10.1109/CVPR.2016.90) · [Proceedings](https://www.cv-foundation.org/openaccess/content_cvpr_2016/html/He_Deep_Residual_Learning_CVPR_2016_paper.html)

Shortcut paths let blocks learn a residual correction to their inputs. The paper investigates optimization difficulties as plain networks deepen.

**Try it** — Train equally deep plain and residual networks on the same images. Inspect training error as well as held-out accuracy.

<a name="paper-37"></a>

### 37 · An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale

Alexey Dosovitskiy et al. · **2021** · *ICLR*  
[arXiv DOI · 10.48550/arXiv.2010.11929](https://doi.org/10.48550/arXiv.2010.11929) · [Preprint](https://arxiv.org/abs/2010.11929)

Image patches become tokens enriched with positional information. A Transformer then learns relationships between patches for image classification.

**Try it** — Compare two pretrained models on a small image collection. Record pretraining data and input resolution before attributing differences to architecture.

<a name="paper-38"></a>

### 38 · You Only Look Once: Unified, Real-Time Object Detection

Joseph Redmon, Santosh Divvala, Ross Girshick and Ali Farhadi · **2016** · *IEEE CVPR*  
[DOI · 10.1109/CVPR.2016.91](https://doi.org/10.1109/CVPR.2016.91) · [Preprint](https://arxiv.org/abs/1506.02640)

YOLO predicts bounding boxes and class probabilities in a single network pass. Joint prediction makes localization speed part of the design.

**Try it** — Detect packages on conveyor images. Report latency on one specified device and separate missed small objects from localization errors.

[Back to subject index](#subject-index)

---

<a name="topic-08"></a>

## 08 · Time series and forecasting

[Practice guide](../13-Time-Series/) · [All subjects](#subject-index)

<a name="paper-39"></a>

### 39 · Another look at measures of forecast accuracy

Rob J. Hyndman and Anne B. Koehler · **2006** · *International Journal of Forecasting*  
[DOI · 10.1016/j.ijforecast.2006.03.001](https://doi.org/10.1016/j.ijforecast.2006.03.001)

Mean absolute scaled error divides forecast errors by an in-sample naive error scale. The scale makes comparisons across series possible when its denominator is positive.

**Try it** — Compare products with different volumes. Compute scaling factors on training data only and flag constant series with a zero denominator.

<a name="paper-40"></a>

### 40 · Forecasting at Scale

Sean J. Taylor and Benjamin Letham · **2018** · *The American Statistician*  
[DOI · 10.1080/00031305.2017.1380080](https://doi.org/10.1080/00031305.2017.1380080)

A decomposable model combines a changing trend, seasonal components and holiday effects. The workflow supports analyst review of unusual forecasts.

**Try it** — Forecast daily orders using only holidays known in advance. Compare against a same-weekday baseline at rolling cutoffs.

<a name="paper-41"></a>

### 41 · Temporal Fusion Transformers for interpretable multi-horizon time series forecasting

Bryan Lim, Sercan Ö. Arık, Nicolas Loeff and Tomas Pfister · **2021** · *International Journal of Forecasting*  
[DOI · 10.1016/j.ijforecast.2021.03.012](https://doi.org/10.1016/j.ijforecast.2021.03.012) · [Preprint](https://arxiv.org/abs/1912.09363)

The model separates static inputs, observed history and known future inputs. Recurrent layers, variable selection and attention combine information across horizons.

**Try it** — Forecast electricity demand at several horizons. Use weather forecasts archived at each cutoff and exclude realized future weather.

<a name="paper-42"></a>

### 42 · DeepAR: Probabilistic forecasting with autoregressive recurrent networks

David Salinas, Valentin Flunkert, Jan Gasthaus and Tim Januschowski · **2020** · *International Journal of Forecasting*  
[DOI · 10.1016/j.ijforecast.2019.07.001](https://doi.org/10.1016/j.ijforecast.2019.07.001) · [Preprint](https://arxiv.org/abs/1704.04110)

An autoregressive recurrent network learns a predictive distribution across related series. Sample paths represent uncertainty over multiple future steps.

**Try it** — Train across several stores. Measure coverage and width of 80% prediction intervals separately for stable and volatile locations.

[Back to subject index](#subject-index)

---

<a name="topic-09"></a>

## 09 · Big data and distributed systems

[Practice guide](../10-Big-Data/) · [All subjects](#subject-index)

<a name="paper-43"></a>

### 43 · MapReduce: Simplified Data Processing on Large Clusters

Jeffrey Dean and Sanjay Ghemawat · **2008** · *Communications of the ACM*  
[DOI · 10.1145/1327452.1327492](https://doi.org/10.1145/1327452.1327492)

Map tasks emit intermediate key-value pairs. The runtime groups records by key, schedules reduction and handles worker failures.

**Try it** — Aggregate events by account. Compare intermediate data volume with and without local partial sums and check that totals match.

<a name="paper-44"></a>

### 44 · The Google File System

Sanjay Ghemawat, Howard Gobioff and Shun-Tak Leung · **2003** · *ACM SOSP*  
[DOI · 10.1145/945445.945450](https://doi.org/10.1145/945445.945450) · [Google Research](https://research.google/pubs/the-google-file-system/)

The design separates metadata coordination from chunk storage and replicates large chunks across machines. Workload assumptions favor streaming access.

**Try it** — Simulate a replicated file split into chunks. Remove a worker and count unavailable chunks under two placement policies.

<a name="paper-45"></a>

### 45 · Resilient Distributed Datasets: A Fault-Tolerant Abstraction for In-Memory Cluster Computing

Matei Zaharia et al. · **2012** · *USENIX NSDI*  
[Proceedings](https://www.usenix.org/conference/nsdi12/technical-sessions/presentation/zaharia)

Immutable partitions keep a record of transformations. Lost partitions can be recomputed from lineage, and reused data can remain in memory.

**Try it** — Run an iterative aggregation with and without caching. Separate the initial cache cost from the speed of repeated passes.

<a name="paper-46"></a>

### 46 · Bigtable: A Distributed Storage System for Structured Data

Fay Chang et al. · **2008** · *ACM Transactions on Computer Systems*  
[DOI · 10.1145/1365815.1365816](https://doi.org/10.1145/1365815.1365816)

Bigtable organizes values by row, column and timestamp. Sorted row ranges influence locality and load distribution.

**Try it** — Compare timestamp-first and device-first row keys on a simulated sensor stream. Measure peak writes per range and ranges read per device.

[Back to subject index](#subject-index)

---

<a name="topic-10"></a>

## 10 · MLOps and software engineering

[Practice guide](../20-Kaggle-Resources/) · [All subjects](#subject-index)

<a name="paper-47"></a>

### 47 · Hidden Technical Debt in Machine Learning Systems

D. Sculley et al. · **2015** · *NeurIPS*  
[Proceedings](https://proceedings.neurips.cc/paper_files/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html)

Data dependencies, feedback loops and fragile configuration can amplify maintenance costs. These problems extend beyond the code that trains the model.

**Try it** — Draw the dependency graph of one forecast. Trace what breaks when an upstream team changes a unit from kWh to Wh.

<a name="paper-48"></a>

### 48 · The ML Test Score: A Rubric for ML Production Readiness and Technical Debt Reduction

Eric Breck, Shanqing Cai, Eric Nielsen, Michael Salib and D. Sculley · **2017** · *IEEE International Conference on Big Data*  
[DOI · 10.1109/BigData.2017.8258038](https://doi.org/10.1109/BigData.2017.8258038)

The rubric organizes checks for data, models, infrastructure and monitoring. It helps teams identify untested assumptions before deployment.

**Try it** — Add tests for duplicate IDs, invalid values and training-serving differences. Demonstrate one controlled failure for each test.

<a name="paper-49"></a>

### 49 · Model Cards for Model Reporting

Margaret Mitchell et al. · **2019** · *ACM FAT&#42;*  
[DOI · 10.1145/3287560.3287596](https://doi.org/10.1145/3287560.3287596) · [Preprint](https://arxiv.org/abs/1810.03993)

A model card describes intended uses, evaluation conditions and limitations. Disaggregated results show where an aggregate score conceals failures.

**Try it** — Write a model card for an order forecast. Include the cutoff date, horizon, store-level errors and one unsupported use.

<a name="paper-50"></a>

### 50 · Datasheets for Datasets

Timnit Gebru et al. · **2021** · *Communications of the ACM*  
[DOI · 10.1145/3458723](https://doi.org/10.1145/3458723) · [Preprint](https://arxiv.org/abs/1803.09010)

Structured questions document a dataset’s purpose, collection, composition, processing, distribution and maintenance. They reveal choices that downstream users would otherwise have to infer.

**Try it** — Write a datasheet for the synthetic orders example. Preserve the generation rules, duplicate handling, exclusions and limitations on real-world inference.

[Back to subject index](#subject-index)

---

[Library home](../README.md) · [Graduate research](../19-Theses-and-Dissertations/) · [Kaggle resources](../20-Kaggle-Resources/)
