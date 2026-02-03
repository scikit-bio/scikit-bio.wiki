Project Ideas for Google Summer of Code (GSoC) 2026
===

## Introduction

[Scikit-bio](https://scikit.bio/) is an open-source Python library for bioinformatics, providing versatile data structures, algorithms and educational resources. It features a comprehensive suite of tools for biological "omics" data analysis, including the processing and analysis of high-dimensional, sparse and knowledge graph-organized data. A paper introducing scikit-bio’s scope and functionality has been published at:

> Aton, M., McDonald, D., Cañardo Alastuey, J. et al. Scikit-bio: a fundamental Python library for biological omic data analysis. _Nat Methods_ (2025). https://doi.org/10.1038/s41592-025-02981-z

The full text of this article is available at: https://rdcu.be/eUcOO.

## Getting started

A comprehensive guideline on how to contribute to scikit-bio is [available here](https://scikit.bio/contribute.html).

## Project Ideas

**Modernizing fundamental bioinformatics algorithms with array API and GPU support**

### Description

scikit-bio provides a mature and widely used collection of foundational algorithms for bioinformatics, supporting tasks such as sequence analysis, distance computation, ordination, and diversity analysis. These algorithms are implemented primarily on top of [NumPy](https://numpy.org/) and [SciPy](https://scipy.org/), enabling efficient and scalable computation on large biological datasets. However, much of this codebase was developed over the past decade, at a time when GPU acceleration and heterogeneous computing were not primary design considerations. As bioinformatics increasingly intersects with large-scale data analysis, machine learning, and AI-driven workflows, there is a growing need for core scientific libraries to interoperate seamlessly with modern array frameworks and hardware accelerators.

Recent advances in the Python scientific ecosystem make this transition both feasible and sustainable. The [Python Array API standard](https://data-apis.org/array-api/latest/) defines a common, library-agnostic interface shared by multiple compliant array libraries, including NumPy, [CuPy](https://cupy.dev/), [PyTorch](https://pytorch.org/), [JAX](https://docs.jax.dev/en/latest/), [Dask](https://docs.dask.org/en/stable/index.html), and others. Many of these libraries provide native GPU support and enable execution on diverse hardware backends. In addition, the [array-api-compat](https://data-apis.org/array-api-compat/) package offers a lightweight compatibility layer that allows libraries to write backend-agnostic code using a unified `xp` namespace, without introducing hard dependencies on specific array implementations.

This project proposes to introduce Python Array API-compliant implementations of selected core algorithms in scikit-bio. The work will focus on refactoring existing NumPy-centric code to use the `xp` namespace, enabling transparent execution on CPUs and GPUs while preserving numerical correctness and performance. These changes will position scikit-bio as a bridge between traditional bioinformatics workflows and modern AI toolkits, allowing it to evolve continuously with the scientific Python ecosystem.

### Examples

We demonstrate the development tasks using two [compositional data](https://en.wikipedia.org/wiki/Compositional_data) transformations that are already present in the scikit-bio codebase:

1. `clr` ([documentation](https://scikit.bio/docs/latest/generated/skbio.stats.composition.clr.html#skbio.stats.composition.clr), [source code](https://github.com/scikit-bio/scikit-bio/blob/0.7.1/skbio/stats/composition/_base.py#L396)): This function performs centered log-ratio (CLR) transformation, a basic preprocessing technique for compositional data. Specifically, it applies an elementwise logarithm followed by centering with the geometric mean. By expressing the `log` and `mean` operations through the backend-agnostic `xp` namespace, the entire computation can be executed transparently on arrays from different libraries and on different devices (CPU or GPU), while preserving the input array’s type and device in the output.
2. `alr` ([documentation](https://scikit.bio/docs/latest/generated/skbio.stats.composition.alr.html), [source code](https://github.com/scikit-bio/scikit-bio/blob/0.7.1/skbio/stats/composition/_base.py#L773)): This function performs additive log ratio (ALR) transformation, another widely used CoDa technique. It requires selecting a reference feature and computing log ratios of all remaining features against it. Programmatically, it requires slicing an N-dimensional tensor into reference and non-reference components, which can be conveniently achieved with NumPy’s `take` and `delete` functions. However, these two functions are not part of the current Python Array API standard. Therefore, we had to implement code from scratch for slicing to ensure that it work consistently across libraries and devices.

### Goals

We have identified the following core algorithms of scikit-bio that are suitable candidates for this project. Selection criteria were a) relevance to modern bioinformatics, b) computational expense on typical datasets, and c) involvement of numerical and array computing. The contributor may select one or several algorithms to work on. Thorough discussion and close communication with the mentor(s) prior to and during the project is essential.

* Alpha diversity metrics. Examples are [`shannon`](https://scikit.bio/docs/latest/generated/skbio.diversity.alpha.shannon.html), [`simpson`](https://scikit.bio/docs/latest/generated/skbio.diversity.alpha.simpson.html) and [`pielou_e`](https://scikit.bio/docs/latest/generated/skbio.diversity.alpha.pielou_e.html).
* Multiplicative replacement ([`multi_replace`](https://scikit.bio/docs/latest/generated/skbio.stats.composition.multi_replace.html)), a zero imputation technique.
* Variance log ratio ([`vlr`](https://scikit.bio/docs/latest/generated/skbio.stats.composition.vlr.html)), a correlation analysis technique for compositional data.
* Differential abundance (DA) tests, including [`ancom`](https://scikit.bio/docs/latest/generated/skbio.stats.composition.ancom.html), [`dirmult_ttest`](https://scikit.bio/docs/latest/generated/skbio.stats.composition.dirmult_ttest.html), and [`dirmult_lme`](https://scikit.bio/docs/latest/generated/skbio.stats.composition.dirmult_lme.html).
* Augmentation techniques, including [`phylomix`](https://scikit.bio/docs/latest/generated/skbio.table.phylomix.html), [`compos_cutmix`](https://scikit.bio/docs/latest/generated/skbio.table.compos_cutmix.html), [`aitchison_mixup`](https://scikit.bio/docs/latest/generated/skbio.table.aitchison_mixup.html) and [`mixup`](https://scikit.bio/docs/latest/generated/skbio.table.mixup.html).
* Ordination (i.e., dimensionality reduction) techniques, including [`ca`](https://scikit.bio/docs/latest/generated/skbio.stats.ordination.ca.html), [`cca`](https://scikit.bio/docs/latest/generated/skbio.stats.ordination.cca.html) and [`rda`](https://scikit.bio/docs/latest/generated/skbio.stats.ordination.rda.html).

### Expected Deliverables

* Array API-compatible re-implementations of selected scikit-bio algorithms. They should be able to consume array objects from any supported backend (e.g., NumPy, PyTorch, JAX) and execute on either CPU or GPU, preserving the input array’s type and device in the output without unnecessary data transfers or round-tripping through NumPy/CPU.
* High-quality, user-facing API documentation.
* Unit tests validating execution success and numerical correctness across supported array libraries and devices.
* Performance benchmarks on representative workloads, ensuring that Array API adoption delivers tangible performance and scalability benefits without regressions.

### Difficulty

Medium

### Project Size

175 hours

### Skills Required

* Strong proficiency in Python, including experience with scientific computing libraries such as NumPy and SciPy.
* Familiarity with array programming concepts, such as indexing, broadcasting, and vectorization.
* Interest in or exposure to emerging scientific computing techniques, such GPU computing and alternative array libraries (e.g., CuPy, PyTorch, JAX).
* Common practices of open source software development, such as Git, unit test, and code review.
* Knowledge of linear algebra, statistics and/or machine learning is highly beneficial.

### Mentors

* Qiyun Zhu ([@qiyunzhu](https://github.com/qiyunzhu))
* Matthew Aton ([@mataton](https://github.com/mataton))
* Igor Sfiligoi ([@sfiligoi](https://github.com/sfiligoi))
* James Morton ([@mortonjt](https://github.com/mortonjt))
* Daniel McDonald ([@wasade](https://github.com/wasade))

### AI Policy

Generative AI usage must be carefully reviewed, clearly documented and transparently disclosed. Please read the [Guidance for GSoC Contributors using AI tooling in GSoC 2026](https://docs.google.com/document/d/1t9GcIBnNXPNO6klRQvU8pL8-uV6afzLo6JUAM299suA/edit?tab=t.0#heading=h.tgbr0z4x9eg5) for details.