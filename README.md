# DefinIT: Organizing Knowledge as a Directed Acyclic Graph of Definitions

## What is the project about?

DefinIT is a knowledge organization system (KOS) [1] whose primary objects of organization are concepts (or we can call them terms, definitions, universals or patterns). 
It organizes the documented, inter-subjective knowledge of a domain - the conceptual content a knowledge community (e.g. mathematicians, computer scientists) shares and communicates through its terminology. 
The project aims to create a hierarchy of precise and unambiguous terminologies for knowledge fields and academic disciplines, removing ambiguity and redundancy in how concepts are defined across domains.

Structurally, DefinIT is a kind of Knowledge Graph [2]: a terminology whose concepts are captured as definitions - named nodes with curated, evolvable content - structured into a directed acyclic graph (DAG). 
The DAG structure constrains the possible connections between definitions: the directed "is based on" relation is the only kind of connection, and it records which more fundamental concepts a definition presupposes. 
The most fundamental definitions (roots) form the foundation of the hierarchy and are independent of any other terms - they can be clearly described without usage of other definitions. 
Definition dependencies define the definition level. 
Over time, the DAG can be updated with more precise and better placed definitions, making the dependency structure of a field's knowledge a first-class, versioned, machine-processable artifact. 
It is a kind of living, systematic creation of glossaries.

The idea for DefinIT emerged from a desire to represent computer science knowledge in a structured, non-redundant way where each concept builds upon clearly defined, smaller elements. 
Inspired by first principles thinking, the project seeks to create a hierarchy of definitions that enables learners to progress logically from foundational ideas to advanced concepts. 
Picking a single definition, the descendant nodes indicate what should be firstly understood to fully understand the chosen definition. 
Keeping the DAG structure enforces us to build a definition on top of the more general concepts. 
It makes it clear how specific is the concept of our interest. 
Going down in the hierarchy we reach low-level definitions that are more general and fundamental. 
Climbing up on the DAG we learn more specific, high-level concepts (see 'tree' dependencies DAG on Figure 1 as an example).

!['tree' dependencies DAG](./docs/img/dag_definition_tree.png)  
Figure 1. 'tree' dependencies DAG.

## Definition as a pattern

Definition can be a word or a phrase that represents a broad category, concept, or a specific instance/entity. 
For instance, *car*, *list*, *human*, *country* represent *general terms*. 
*My car*, *your todo list*, *Albert Einstein*, *Poland* are singular instances of these general terms or so-called *singular terms*. 
DefinIT mainly focuses on *general terms* (or *classes*, or *universals*), but it does not entirely exclude singular terms.

To phrase it differently, a definition describes a pattern: a recurring, recognizable set of characteristics that can be described within a specific field. 
A helpful analogy for such patterns is Conway's Game of Life, a cellular automaton in which complex, persistent structures emerge from a small set of simple rules. 
DefinIT's compositional assumption is similar in spirit: complex concepts are built from simpler, more fundamental ones under explicit dependency relations.

![Snapshot of Conway's Game of Life](./docs/img/conway.png)  
Figure 2. Snapshot of Conway's Game of Life.

Recognizable regularities of this kind appear at many levels of reality - physics, biology, ecosystems, astronomy - and their hierarchical organization is studied within the integrative-levels tradition of knowledge organization [3] and formalized for perception-related domains in pattern theory [4]. 
DefinIT works one level up: its patterns are the concepts a knowledge community recognizes and names, and the DAG records how they compose.

## Definition properties

### Name

The definition name is a string that represents the concept being defined. 
The name should be concise, clear, and unambiguous as much as possible.

### Field

Each definition belongs to exactly one *field* (e.g. `mathematics`, `computer_science`). 
The field is used for grouping and navigating through definitions. 
On Figure 3, we can see a visualization of the "trie" definition's dependencies. 
The dependencies come from two different fields: "mathematics" and "computer_science".

!['trie' dependencies DAG](./docs/img/dag_definition_trie.png)  
Figure 3. 'trie' dependencies DAG.

### ID

The definition name and the definition field form together a unique identifier for each definition (`definition_id = <field>/<name>`). 
Since the field is part of the unique identifier, we can have multiple definitions with the same name but different fields e.g. "set" in mathematics and "set" in computer science may be understood differently. 
The property "field" is introduced because of the ambiguity of the English language. 
Other properties can be added to avoid ambiguity. 
It's all due to language limitations and it is a secondary concern. 
The primary concern is to recognize patterns and have a unique identifier for each definition describing a specific concept/pattern.

### Content

The main part of the definition is its content, which provides the actual explanation or description of the concept. 
It also includes references to other definitions. 
A definition content can and should be updated (by contributors, experts, LLM-assisted tools, etc.) over time to reflect new knowledge or improve clarity.

### [OPTIONAL] Aliases

A definition can have multiple aliases, which are alternative names or labels for the same concept.

### [OPTIONAL] Use case

A real-life example of how the definition is used in practice. 
It can be a sentence or a paragraph. 
It should not contain any higher-level definitions. 
It can be used to illustrate the definition's meaning and provide context for its application.

## Literature Review

### Standardized glossaries in computing

In the early stages of the field, the importance of an unambiguous expert language has been highlighted. 
In 1954, Grace Hopper, a pioneer in computer programming, wrote a "First Glossary of Programming Terminology"[5].
She was working on the first programming language to express operations using English-like statements. 
The language was later called FLOW-MATIC, originally known as B-0 (Business Language version 0). 
She recognized the need for a standardized glossary to facilitate communication among programmers and engineers.
This glossary was one of the first attempts to create a common language for computer science. 
It laid the groundwork for future efforts to standardize terminology in the field.

In the 1960s, the Association for Computing Machinery (ACM) established a committee to develop a standardized glossary for computer science.
In 1964, the committee produced the "ACM Computing Classification System"[6], which provided a hierarchical classification of computing topics and terms.
The current version (from 2012) of the "ACM Computing Classification System" is widely used in academic publishing and research to categorize computer science literature. 
It has a tree structure with a set of classes and subclasses that cover various areas of computer science, including algorithms, programming languages, software engineering, and artificial intelligence.

In the 1970s, the IEEE (Institute of Electrical and Electronics Engineers) also recognized the need for standardized terminology in computer science and engineering.
They established the "IEEE Standard Glossary of Software Engineering Terminology"[7], which provided definitions for key terms in software engineering.

In the 1980s and 1990s, as computer science and technology continued to evolve rapidly, there were numerous efforts to create standardized glossaries in various subfields of computer science.
For example, the Object Management Group (OMG) developed the Unified Modeling Language (UML)[8], which included a standardized set of terms and symbols for modeling software systems. 
In the 2000s and beyond, the rise of the internet and online resources led to the creation of numerous glossaries and dictionaries for computer science terminology.
Many universities and organizations began to publish their own glossaries and dictionaries, and online platforms like Wikipedia became valuable resources for finding definitions and explanations of computer science terms.

### Terminology science

Terminology science studies concepts, conceptual systems and their labels (terms), in contrast to lexicography, which studies words and their meanings. 
Its foundation is the General Theory of Terminology of Eugen Wüster [9], which treats a discipline's concepts as a structured system to which terms are then assigned. 
Later schools - the communicative theory of terminology [10], the sociocognitive approach [11] and frame-based terminology [12] - relativized the ideal of fully crisp, context-independent concepts. DefinIT stands in the concept-first (onomasiological) tradition: the definition object is primary, while its name and aliases are labels attached to it. 
The concept-first program was carried further in knowledge organization by Ingetraut Dahlberg, founding editor of the journal *Knowledge Organization*, whose concept theory and fully-faceted Information Coding Classification organize knowledge as a system of rigorously defined concept units [13].

### Philosophy of definitions

The philosophy of definition distinguishes real from nominal definitions and stipulative, descriptive, explicative and ostensive definitions, and formulates two classical criteria: conservativeness (a definition should not let us establish new claims) and eliminability (the defined term should be replaceable by its definiens) [14]. 
It has also long been observed that definitional chains cannot regress forever: ultimately they must terminate in terms that are understood directly - Russell argued that all nominal definitions "must lead ultimately to terms having only ostensive definitions" [14]. 
The same question resurfaces in knowledge organization, where Hjørland's review of semantic primitives and compositionality surveys candidate foundational units for knowledge organization systems - while himself remaining skeptical of the ideal of a fixed set of primitives [15]. 
DefinIT operationalizes this regress as an explicit data structure: root definitions are such primitives, and the acyclicity constraint rules out definitional circularity by construction.

### Symbol grounding

The symbol grounding problem is the problem of how the meaning of symbols can be intrinsic to a symbol system rather than "parasitic on the meanings in our heads": a dictionary followed blindly cycles endlessly from one definition to another [16]. 
Blondin Massé, Harnad et al. formalized dictionary graphs and defined the reachable set of a vocabulary: everything that can be learned through definitions alone once a smaller kernel vocabulary is already grounded [17]. 
DefinIT's roots play exactly the role of such a kernel [18] - with no additional pre-grounded vocabulary required, since the roots are self-understandable - they must be understandable without reference to other definitions - and every non-root definition is reachable from them along explicit "is based on" edges.

### Prerequisite structures in education

Educational research has long emphasized the role of prior knowledge: in Ausubel's words, "the most important single factor influencing learning is what the learner already knows" [19][20]. 
Concept maps were developed by Novak to represent meaningful learning as networks of concepts connected by labeled linking phrases [20]. 
Knowledge space theory, introduced by Doignon and Falmagne [21] and applied in tutoring systems such as ALEKS, models a discipline as a set of concepts ordered by prerequisite relations. 
The "is based on" DAG of DefinIT is a curated prerequisite structure: given a definition, the definitions it ultimately builds on form a ready-made learning path, and definition levels reflect prerequisite depth.

### Knowledge graphs, thesauri and ontologies

Semantic networks date back at least to Porphyry's commentary on Aristotle's categories and were implemented computationally by Richens (1956) and Quillian in the 1960s [22]. 
WordNet groups words into synsets linked by relations such as hypernymy and hyponymy [23]. SKOS is the W3C recommendation for publishing thesauri, classifications and controlled vocabularies as linked data [24]. 
The Gene Ontology organizes tens of thousands of terms covering three domains of biology in a directed acyclic graph using a small set of relations (`is_a`, `part_of`) [25]. 
Recent work in the knowledge organization community makes this missing structural ingredient explicit: existing systems have been argued to lack a mechanism for expressing asymmetric dependency, with knowledge best organized by ontological dependency rather than disciplinary convention [3]. 
The principle of cognitive unity ranks knowledge organization systems by their internal cognitive architecture, up to systems built from explicit "cognitive roots" [26]. 
What distinguishes DefinIT from these systems is the relation discipline and the role of content: there is exactly one relation type ("is based on"), it is enforced to be acyclic, and each node carries a curated, evolvable definition rather than serving as a label for entities.

### Pattern theory

Pattern theory, formulated by Ulf Grenander, is a mathematical formalism for describing knowledge of the world as patterns: configurations combinatorially assembled from primitive generators, with typed bond relations constraining how generators may combine [4]. 
In contrast to algorithm-first approaches in artificial intelligence, it provides a vocabulary to articulate pattern concepts in precise language; David Mumford cast it as "the mathematics of perception", grounded in Bayesian statistical inference [27].
DefinIT shares its compositional worldview - complex wholes built from primitives under explicit combination rules, as in the "definitions as pattern" view above - but departs from its statistical machinery and perceptual, signal-level domain.
The DAG is a curated, deterministic concept system rather than a stochastic model. 
The relation to pattern theory is structural, not methodological: both independently defend the principle that knowledge is compositional from primitives.

### Positioning

Earlier efforts concentrated on nomenclature within a single field. 
DefinIT generalizes the approach across disciplines and makes the dependency structure between definitions itself a first-class, versioned, machine-processable artifact constrained to a single acyclic relation - the kind of theoretically grounded yet machine-processable knowledge organization system that current field-level debates call for [28].

## Case study

The literature review above did not reveal a glossary with such a structure, so we have attempted to create one, starting with a case study in computer science. 
Two sources of data have been used:

- "Cracking the Coding Interview" book.
- "Leetcode" online platform (150 most common problems).

As a reminder, the main focus of DefinIT is to create a glossary of definitions, not a dictionary, focusing on specialized terms.
Some words and phrases from these sources have been selected and defined. 
The other words and phrases are treated as "non-definitions". Such "non-definitions" would fit into a dictionary, but do not deserve to be a part of a glossary.
A specific criterion for selecting a term as a definition should be established more precisely.
For now, it was based on the subjective judgment of the contributors.
380 definitions have been selected and defined.
Taken together, the content of all definitions contains around 1700 unique, "non-definition" words. 
On Figure 4, we can see 10 "non-definition" words with the highest number of occurrences in the content of all definitions.

!['non-definition' words](./docs/img/non-def.png)  
Figure 4. Most common, 'non-definition' words.

The created DAG contains 1783 references (edges) between definitions. The DAG has 30 levels. 
A histogram showing the number of definitions per level can be seen in Figure 5.

![Number of definitions per level](./docs/img/hist.png)  
Figure 5. Number of definitions per level.

A more user-friendly visualization of the DAG can be found on the website https://k4liber.github.io/definit-dsa . 
The website is a demo of a learning platform built on top of DefinIT. 
It allows to navigate through the definitions and their dependencies, and to learn the concepts in a structured way.

## Applications of DefinIT

- Learning a new field of knowledge.
- Deepening understanding of a specific topic/term.
- Specifying an unambiguous language that experts in a field reference to, improving the quality and clarity of communication.
- Enhancing training or tuning data, RAGs, or parts of prompts, for LLM-based systems.
- Studying all specialized terms and concepts within a specific book (as a pre-reading exercise).
- Learning all specific terms and concepts within a presentation (to be better prepared for a lecture).

## How to create definitions?

It is a tedious process to create such knowledge structure. 
A solid understanding of an abstraction level for each definition is needed. 
The creation process forces a deep understanding of the concepts and their unambiguous definitions. 
LLM-based tools can automate some part of the work.

## Mentioned materials

1. B. Hjørland, "What is Knowledge Organization (KO)?", Knowledge Organization 35(2/3), 86-101, 2008.

2. "A Common Sense View of Knowledge Graphs", Mike Bergman, https://www.mkbergman.com/2244/a-common-sense-view-of-knowledge-graphs/

3. H. Alwis, "Organizing Knowledge by Constraint and Complexity: A Four-Realm Taxonomy as Diagnostic Overlay for Mapping Human Agency Within Nested Cosmic, Planetary, Ecological, and Civilizational Systems", Knowledge Organization 53(3), 2026, https://doi.org/10.31083/KO50861

4. U. Grenander, "General Pattern Theory", Oxford Science Publications, 1994.

5. "Report to ACM: First Glossary of Programming Terminology", Grace Hopper, https://archive.computerhistory.org/resources/text/Knuth_Don_X4100/PDF_index/k-8-pdf/k-8-u2741-2-ACM-Glossary.pdf

6. "ACM Computing Classification System", Association for Computing Machinery, https://dl.acm.org/ccs

7. "IEEE Standard Glossary of Software Engineering Terminology", IEEE, https://ieeexplore.ieee.org/document/159342

8. "Unified Modeling Language", Object Management Group, https://www.omg.org/spec/UML

9. E. Wüster, "Einführung in die allgemeine Terminologielehre und terminologische Lexikographie", Springer, 1979.

10. M. T. Cabré, "La terminología: representación y comunicación", Empúries, 1999.

11. R. Temmerman, "Towards New Ways of Terminology Description: The Sociocognitive Approach", John Benjamins, 2000.

12. P. Faber et al., "Process-oriented terminology management in the domain of Coastal Engineering", Terminology 12(2), 2006.

13. I. Dahlberg, "The Information Coding Classification (ICC): A Modern, Theory-Based Fully-Faceted, Universal System of Knowledge Fields", Axiomathes 18(2), 2008, https://doi.org/10.1007/s10516-007-9026-8

14. "Definitions", Stanford Encyclopedia of Philosophy, https://plato.stanford.edu/entries/definitions/

15. B. Hjørland, "Semantic primitives and compositionality: An Annual Review of Information Science and Technology (ARIST) paper", Journal of the Association for Information Science and Technology 77(1), 198-223, 2026, https://doi.org/10.1002/asi.70011

16. S. Harnad, "The Symbol Grounding Problem", Physica D 42(1-3), 1990.

17. A. Blondin Massé, G. Chicoisne, Y. Gargouri, S. Harnad, O. Picard, O. Marcotte, "How Is Meaning Grounded in Dictionary Definitions?", TextGraphs-3 at COLING 2008, https://arxiv.org/abs/0806.3710

18. O. Picard, A. Blondin Massé, et al., "Hierarchies in Dictionary Definition Space", 2009, https://arxiv.org/abs/0911.5703

19. D. P. Ausubel, "Educational Psychology: A Cognitive View", Holt, Rinehart and Winston, 1968.

20. J. D. Novak, D. B. Gowin, "Learning How to Learn", Cambridge University Press, 1984.

21. J.-P. Doignon, J.-C. Falmagne, "Spaces for the assessment of knowledge", International Journal of Man-Machine Studies 29(2), 1985.

22. J. F. Sowa, "Semantic Networks", Encyclopedia of Artificial Intelligence, Wiley, 1987.

23. G. A. Miller, "WordNet: A Lexical Database for English", Communications of the ACM 38(11), 1995.

24. A. Miles, S. Bechhofer (eds.), "SKOS Simple Knowledge Organization System Reference", W3C Recommendation, 2009, https://www.w3.org/TR/skos-reference/

25. The Gene Ontology Consortium, "Gene ontology: tool for the unification of biology", Nature Genetics 25(1), 2000.

26. M. Amirhosseini, "An Introduction to the Principle of Cognitive Unity in the Structure of KOSs", Knowledge Organization 53(3), 2026, https://doi.org/10.31083/KO47986

27. D. Mumford, "Pattern theory: the mathematics of perception", Proceedings of the International Congress of Mathematicians (ICM), Beijing 2002, vol. 1, 401-422, https://arxiv.org/abs/math/0212400

28. R. Szostak, "Some Reflections on the State of the Field of Knowledge Organization", Knowledge Organization 53(3), 2026, https://doi.org/10.31083/KO51073

## Related materials/concepts/links (not referenced in the text)

I. "What is Knowledge Representation in Artificial Intelligence?", 
Sumeet Bansal, https://www.analytixlabs.co.in/blog/what-is-knowledge-representation-in-artificial-intelligence

II. "Ontology", wikipedia, https://en.wikipedia.org/wiki/Ontology

III. "Theory of categories", wikipedia, https://en.wikipedia.org/wiki/Theory_of_categories

IV. "Universal (metaphysics)", wikipedia, https://en.wikipedia.org/wiki/Universal_(metaphysics)

V. "Class (philosophy)", wikipedia, https://en.wikipedia.org/wiki/Class_(philosophy)

VI. "KBpedia", https://kbpedia.org/

VII. "Charles Sanders Peirce", wikipedia, https://en.wikipedia.org/wiki/Charles_Sanders_Peirce

VIII. "A Knowledge Representation Practionary", Michael K. Bergman, https://www.mkbergman.com/a-knowledge-representation-practionary/

IX. "Knowledge space", wikipedia, https://en.wikipedia.org/wiki/Knowledge_space

X. "Concept map", wikipedia, https://en.wikipedia.org/wiki/Concept_map

XI. "WordNet", wikipedia, https://en.wikipedia.org/wiki/WordNet

XII. "Gene Ontology", wikipedia, https://en.wikipedia.org/wiki/Gene_Ontology

XIII. "Semantic network", wikipedia, https://en.wikipedia.org/wiki/Semantic_network

XIV. "Formal concept analysis", wikipedia, https://en.wikipedia.org/wiki/Formal_concept_analysis

XV. "Metamath", wikipedia, https://en.wikipedia.org/wiki/Metamath

XVI. "Symbol grounding problem", wikipedia, https://en.wikipedia.org/wiki/Symbol_grounding_problem

XVII. "Applying Terminological Methods to Lexicographic Work: Terms and Their Domains", Ana Salgado/Rute Costa/Toma Tasovac, https://d-nb.info/1277050627/34

XVIII. "International Information Centre for Terminology", wikipedia, https://en.wikipedia.org/wiki/Infoterm

XIX. "Wüster’s View of Terminology", Mitja Trojar, https://www.academia.edu/34943245/W%C3%BCsters_View_of_Terminology

XX. "The General Theory of Terminology: A Literature Review and a Critical discussion.", Kirsten Packeiser

XXI. "Conceptual graph", John Florian Sowa, https://en.wikipedia.org/wiki/Conceptual_graph

XXII. "Partial order", https://en.wikipedia.org/wiki/Partially_ordered_set

XXIII. "Topological sorting", https://en.wikipedia.org/wiki/Topological_sorting

XXIV. "Educational prerequirement"/"Educational prerequisite"

XXV. "Hypernymy and hyponymy", https://en.wikipedia.org/wiki/Hypernymy_and_hyponymy

XXVI. "Synonymy and polysemy", Jiwei Ci, https://www.sciencedirect.com/science/article/abs/pii/0024384187900507

XXVII. "Unit of understanding", Rita Temmerman, https://www.jbe-platform.com/content/books/9789027257789-tlrp.23.15tem, https://scispace.com/pdf/towards-new-ways-of-terminology-description-the-4suqi4tgj1.pdf

XXVIII. "Infinite regress", wikipedia, https://en.wikipedia.org/wiki/Infinite_regress

XXIX. "Definienda/definientes"

XXX. "Disambiguation of a dictionary"

XXXI. "Knowledge space", wikipedia, https://en.wikipedia.org/wiki/Knowledge_space

XXXII. "Singular term", Wikipedia, https://en.wikipedia.org/wiki/Singular_term

XXXIII. "Terminology", Wikipedia, https://en.wikipedia.org/wiki/Terminology_science

XXXIV. "Semantic Networks", John F. Sowa, https://www.jfsowa.com/pubs/semnet.htm

XXXV. "The GO hierarchy", https://www.geneontology.org/docs/ontology-documentation/

XXXVI. "Ontology relations", https://www.geneontology.org/docs/ontology-relations/

XXXVII. "Theory of descriptions", https://en.wikipedia.org/wiki/Theory_of_descriptions

XXXVIII. "Logical atomism", https://en.wikipedia.org/wiki/Logical_atomism

XXXIX. "Metaphysics", https://en.wikipedia.org/wiki/Metaphysics

XL. 

## For contributors

### Python package

#### Installation

`uv sync --extra dev`

#### Build

`uv build`

#### Deploy

`uv publish --token <pypi_token>`
