Author: Joannah Nanjekye

## Introduction

SymPy documentation is currently difficult to navigate for users since the key topics are hidden in a big table of contents. After an audit of the documentation, this documentation discusses a way forward for the reorganization of the SymPy documentation. 

## Scope

The main aim of the reorganization is to achieve the following goals:

- Reorganize the documentation following the [Diátaxis documentation structure](https://diataxis.fr/).
- Migrate a few agreed-upon contents from the wiki pages.
- Ensure the documentation pages are responsive.

## Proposed Documentation Structure

As pointed out earlier, we propose using the Diátaxis documentation structure. The structure dictates that the documentation is divided into four main parts; *Getting started, How-to guides, Reference, and Explanation*. According to SymPy's needs, Diátaxis's four-category documentation structure works better than other tools we know of like DITA and Redhat's modular documentation system. The structure gives a clear scope and sets a clear tone on where each piece of information should go,  for both users and documentation authors.

### Content for each of the categories

This is a discussion on what type of SymPy documentation should live in each of the Diátaxis documentation categories.

**Getting Started**

The sections on installation and tutorial from the documentation can be migrated to this category. In addition, we propose collecting any other information and quick links under a common "About SymPy" section, also in this category. See the detailed table of contents the full layout of sections.

**Tutorials**

SymPy has documentation whose sole aim is to act as [tutorials](https://docs.sympy.org/latest/tutorial/index.html) on different topics of the project. This content on tutorials is the best fit for this section. We just need to do a bit of recording and reorder of the sections in the current tutorials documentation for better flow.

Since we are trying to reorder and clear the tone of documentation, this section can include a new tutorial on how to write a tutorial for tutorial authors. This is debatable and I would understand if we left it out as out of scope or not a priority.

**Reference**

This category can have the SymPy Modules reference. As advised by Aaron, we can then have the clear distinction between public and internal APIs under this section too.

**How-to Guides**

The SymPy documentation under Gotchas and Pitfalls should perfectly fit in this category but we can also have the documentation style guide too under this section.

## Migrating Pages from the Wiki

We agreed that reordering and migrating pages from the wiki is out of scope of this project however we also pointed out sections from the wiki pages that could make sense to be migrated now, namely:

- Idioms and antipatterns
- The "SymPy vs." pages
- SymPy papers
- Args invariant
- Automatic simplification

The last two will require a rewrite to make them consistent with how documentation is written.

# Responsiveness of Documentation

To ensure the documentation scales on different screens, We should add some CSS/Js styles and apply appropriate classes to allow for responsive columns.

## Detailed Documentation Structure

In light of the discussion in this document, the following is the proposed new structure of the Sympy documentation.

[Geting Started]()
* [About SymPy]()
  - How it works
  - Architecture
  - SymPy vs Other libraries
  - License
  - SymPy Papers
  - Citing SymPy
  - Planet SymPy
  - SymPy logos
  - Blogs, News, Magazines
  - Financial and Infrastructure Support
  - FAQ
* [Installation]()
    - Anaconda
    - Git
    - Other Methods
    - Run SymPy
    - Mpmath
    - Questions
* [SymPy Tutorial]()
    - Preliminaries
    - Introduction
    - Gotchas
    - Basic Operations
    - Printing
    - Simplification
    - Calculus
    - Solvers
    - Matrices
    - Advanced Expression Manipulation

[Explanation]()
* [Gotchas and Pitfalls]()
    - Introduction
    - Equals Signs (=)
    - Variables
    - Symbolic Expressions
    - Special Symbols
    - Getting help from within SymPy
* [SymPy Special Topics]()
    - Introduction
    - Finite Difference Approximations to Derivatives
    - Classification of SymPy objects
    - Args invariant
    - Automatic simplification

[How-to Guides]()
* [SymPy Documentation Style Guide]()
    - General Guidelines
    - Types of Documentation
    - Getting Started
    - Narrative Documentation Guidelines
    - Docstring Guidelines
    - Sample Docstring
    - Docstrings for Classes that are Mathematical Functions
    - Best Practices for Writing Docstrings
    - Importing Docstrings into the Sphinx Documentation
    - Cross-Referencing

[API Reference]()
* [Public Modules]()
    - abc
    - Algebras
    - Assumptions
    - Calculus
    - Category Theory
    - Code Generation
    - Combinatorics
    - Concrete
    - Core
    - Cryptography
    - Differential Geometry
    - Diophantine
    - Discrete
    - Numerical Evaluation
    - Functions
    - Geometry
    - Holonomic
    - Inequality Solvers
    - Integrals
    - Computing Integrals using Meijer G-Functions
    - The G-Function Integration Theorems
    - The Inverse Laplace Transform of a G-function
    - Implemented G-Function Formulae
    - Internal API Reference
    - Interactive
    - Lie Algebra
    - Logic
    - Matrices
    - Number Theory
    - Numeric Computation
    - ODE
    - Parsing
    - PDE
    - Physics
    - Plotting
    - Polynomial Manipulation
    - Printing
    - Term Rewriting
    - Series
    - Sets
    - Simplify
    - Solvers
    - Solveset
    - Stats
    - Tensor
    - Testing
    - Utilities
    - Vector

* [Internal Modules]()
    - Decorator

## Schedule

Activity | Schedule | Deliverable | Status
--- | --- | --- | ---
Audit the documentation | 17 May - 3 June | Presentation of initial audit  | Done
Prepare audit report | 3 - 17 June | Audit report | Done
Work on website Layout | 17 June - 1 July | A PR consisting of the main sections of the docs| In progress
Work on the "Getting started" Section | 1 July - 30 July | A PR of the "Getting started" Section| Not done
Work on the "How-to Guides" Section | 1 Aug - 30 Aug | A PR of the "How-to Guides" Section| Not done
Work on the "Technical reference" Section | 1 Sept - 30 Sept | A PR of the "Technical reference" Section| Not done
Work on the "Explanation" Section | 1 Oct - 30 Oct | A PR of the "Explanation" Section| Not done
Project finalization | 1 Nov - 16 Nov | A final project report and evaluation| Not done

## Conclusion

I have discussed an action plan for the work in the project including a schedule.
This schedule assumes a 10 hour/week work, which means a months-work is the 
equivalent of 1 weeks' work.





