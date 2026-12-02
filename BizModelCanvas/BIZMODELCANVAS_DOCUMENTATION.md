# BizModelCanvas Module

## 1. Purpose

BizModelCanvas is a set of jArchi tools for inspecting Business Model Canvas (BMC) content in an Archi model,
analyzing value-proposition structures, and translating between BMC and ArchiMate-oriented views. Its scope is
model-level analysis and transformation; it does not determine whether an organization's business model is viable or
complete.

## 2. Research basis

The module's BMC-to-ArchiMate transformation is informed by the Open Group white paper, which demonstrates how BMC
building blocks can be represented with ArchiMate business-layer concepts and with strategy and motivation concepts,
and illustrates views such as Value Proposition, Customer Interaction, and Core Capability [1]. The quantitative
alignment study by Engelsman et al. describes a different, more specific method: connecting quantified e3value business
models with ArchiMate enterprise architectures to derive workload requirements and relate architecture costs and
investments to business value [2]. BizModelCanvas does not implement that e3value method; the study provides research
context for relating business models and architecture quantitatively, not a description of this module's algorithms.

The BMC itself organizes a business model into nine interrelated building blocks [3]. BizDiag's detection rules,
relationship heuristics, analyses, and generated layouts are software implementation choices informed by the cited
modeling work; they should not be read as a verbatim or exhaustive implementation of either paper.

### 2.1 "Modeling the Business Model Canvas with the ArchiMate® Specification"

Ed Walters's white paper, *Modeling the Business Model Canvas with the ArchiMate Specification: Using the ArchiMate 
Specification to Model the Building Blocks of the Business Model Canvas*, published by The Open Group as document W195, 
provides an important methodological foundation for the BizModelCanvas transformation [1]. The version referenced in the 
BizDiag documentation is identified as the February 2020 edition, based on ArchiMate 3.1. Walter's white paper has been 
the pivotal paper whose pragmatic methodology has been widely been leveraged in developing the BizModelCanvas script 
suite.

The paper explores how the nine building blocks of the Business Model Canvas (BMC) can be represented using the 
ArchiMate modeling language. Rather than proposing an alternative business modeling methodology, Walters demonstrates 
how existing ArchiMate concepts and relationships can be applied to represent the BMC's structure and underlying 
business concepts [1].

A key consideration in this approach is the selection of appropriate ArchiMate elements and relationships while 
maintaining a consistent level of abstraction. Although ArchiMate supports modeling across multiple enterprise layers 
and levels of detail—from strategic capabilities to operational business behavior and technological infrastructure—the 
BMC is intended to provide a comparatively high-level view of an organization's business model.

Consequently, combining strategic business model concepts with detailed operational or technological elements without a 
clearly defined modeling purpose can undermine the clarity and coherence of the resulting model.

To address this, Walters discusses alternative ArchiMate representations of the BMC, each suited to a different modeling 
purpose and perspective. These alternatives provide the conceptual basis for understanding how business model 
information can be translated into ArchiMate views while preserving the intent and abstraction level of the original 
canvas [1].

### 2.2 Academic research connecting business models and Enterprise Architecture

The relationship between Business Model Canvas and Enterprise Architecture is not merely a practical modeling 
convenience. It has been investigated in academic research, particularly in the areas of enterprise modeling, business 
model ontology, architectural alignment, and strategic decision-making. Before examining Ed Walters's paper, let's look 
at some of the important research contributions that establish the academic context for this integration.

#### 2.2.1 "Mapping the Business Model Canvas to ArchiMate"

One of the important early academic contributions is the paper: "Mapping the Business Model Canvas to ArchiMate", by 
Lucas Onno Meertens, Maria-Eugenia Iacob, Lambertus Johannes Maria Nieuwenhuis, Henk Jonkers, Marten van Sinderen, and 
Dick Quartel, presented at the 27th ACM Symposium on Applied Computing in 2012. The researchers address an important 
problem. Many IT projects begin with technological possibilities rather than with a clear understanding of the business 
model they are intended to support. As a result, organizations may invest in systems that are technically successful but 
do not produce the expected business value. The authors argue that the design process should begin with the creation and 
analysis of one or more business models, which can subsequently be translated into Enterprise Architecture.
They propose a formal mapping between Osterwalder's Business Model Canvas and ArchiMate. This is important because it 
establishes a conceptual bridge between business modeling and Enterprise Architecture [4].
Rather than maintaining the business model as an isolated document, the enterprise can represent its business logic in 
an architecture modeling environment. The paper also identifies several advantages of such a mapping:

- It provides a formal basis for modeling business models in ArchiMate.
- It facilitates traceability between business requirements and architectural specifications.
- It enables analysis of alternative business cases and architecture designs.
- It provides a way to investigate the business impact of architectural changes.
- This research provides an important academic foundation for the general idea behind BizModelCanvas.
- It supports the proposition that a business model can be represented through a formal architectural language, rather 
  than remaining solely in the form of a visual canvas [4].

#### 2.2.2 "From Enterprise Architecture to Business Models and Back"

Another particularly relevant publication is: "From Enterprise Architecture to Business Models and Back, published in 
Software and Systems Modeling in 2014." The authors include Maria-Eugenia Iacob, Lucas Onno Meertens, Henk Jonkers, Dick 
Quartel, Lambertus Johannes Maria Nieuwenhuis, and Marten van Sinderen. This research takes the relationship between the 
two disciplines further. Its central proposition is that changes in an organization's Enterprise Architecture can have 
corresponding consequences for its business model. Conversely, changes in the business model may require changes in the 
Enterprise Architecture. Consider an organization that introduces a new digital service. This may require new 
applications, additional infrastructure, changes to business processes, and new organizational capabilities. However, 
these architectural changes should not be evaluated exclusively from a technical perspective. We also need to understand 
whether they contribute to the organization's business model. Such a mutual relationship between business models and 
Enterprise Architecture is important for strategic decision-making, and hence secures the relevance of BizModelCanvas in 
BizDiag software suite [5]. The paper poses several important questions that can be addressed by analyzing. These questions 
include:

- Do they improve the value proposition?
- Do they enable access to new customer segments?
- Do they change the cost structure?
- Do they introduce new revenue streams? 

The researchers propose an approach for relating ArchiMate enterprise models to Business Model Canvas representations. 
They also present a method for supporting business-model-driven migration from a baseline architecture to a target 
architecture. This introduces an important concept: traceability between business-model decisions and architectural 
change. For Enterprise Architects, this is particularly valuable.
It means that we can investigate not only what needs to change in the architecture, but also why that change matters to 
the business.

#### 2.2.3 "Modeling Resources and Capabilities in Enterprise Architecture"

A third relevant research contribution is: "Modeling Resources and Capabilities in Enterprise Architecture: A 
Well-Founded Ontology-Based Proposal for ArchiMate", published in Information Systems in 2015. The authors include 
Carlos L. B. Azevedo, Maria-Eugenia Iacob, João Paulo A. Almeida, Marten van Sinderen, Luís Ferreira Pires, and 
Giancarlo Guizzardi. This paper is particularly relevant to our discussion of capabilities and resources. The 
researchers investigate how resources, capabilities, and competences should be represented in Enterprise Architecture. 
They emphasize that these concepts are important for strategic management, capability-based planning, and resource 
management [6].

However, simply introducing an element called Capability into a modeling language is not sufficient. We also need to 
define precisely what a capability means and how it relates to the organizational structures and resources that enable 
it. The researchers use ontological analysis to examine the semantics of these concepts and identify weaknesses in 
earlier modeling proposals. They subsequently propose a revised conceptualization intended to improve the clarity and 
usefulness of capability and resource modeling. One important implication is that capabilities provide a strategic 
abstraction of what an organization is able to achieve, while resources represent assets that can be employed to support 
those capabilities. Consider an organization that possesses sophisticated software, skilled personnel, and physical 
infrastructure. These resources alone do not tell us what the organization is capable of achieving [6].

We need to understand how those resources are combined and employed to produce organizational capabilities.
This research helps explain why capability and resource relationships deserve particular attention in Enterprise 
Architecture. It is related research context for interpreting the strategic meaning of the Core Capability View, 
although it is not one of the three references explicitly listed in the BizModelCanvas documentation.

#### 2.2.4 Quantitative Alignment of Enterprise Architectures with the Business Model

Finally, let's consider a paper explicitly referenced in the BizModelCanvas documentation: Quantitative Alignment of 
Enterprise Architectures with the Business Model, by Wilco Engelsman, Jaap Gordijn, Timber Haaker, Marten van Sinderen, 
and Roel Wieringa. This paper was presented at the 40th International Conference on Conceptual Modeling in 2021. Its 
contribution is different from the mapping approach discussed by Walters. The researchers investigate how quantified 
business models can be connected to Enterprise Architecture performance requirements. Their approach uses E3value to 
represent and quantify business value models and ArchiMate to represent the Enterprise Architecture. The underlying 
problem is particularly interesting [7].

Suppose a business model is being scaled up. The organization may need a different IT architecture to support the 
increased business volume. This architectural change may require additional investments and introduce different
operational expenses. Consequently, the business model itself may need to be recalculated. The researchers demonstrate 
how performance requirements can be derived for an ArchiMate architecture from a quantified E3value business model. 
They also demonstrate how architectural investments and expenses can be aggregated and fed back into the E3value model.
This creates a quantitative relationship between business value and architectural costs. However, there is an important 
distinction to make here. BizDiag's BizModelCanvas module does not implement the E3value methodology or the quantitative 
alignment algorithms proposed in this research. The paper is included as related research because it demonstrates a more 
advanced direction in connecting business models with Enterprise Architecture. It helps explain the potential for future 
research and development in Business Model Intelligence, but it should not be interpreted as a description of the 
algorithms currently implemented in the module [7].

### 2.3 What these studies collectively tell us

If we look at these publications together, we can identify several complementary research directions. Meertens and 
colleagues establish the conceptual mapping between the Business Model Canvas and ArchiMate. Iacob and colleagues 
investigate the bidirectional relationship between business model changes and architectural changes. Azevedo and 
colleagues clarify the semantics of resources and capabilities in Enterprise Architecture. Engelsman and colleagues 
investigate quantitative alignment between business value and architectural performance, investments, and expenses. 
These contributions demonstrate that business model representation, architectural modeling, strategic capability 
management, and financial analysis are closely related research areas. They also help explain why a structured Business 
Model Canvas representation can be useful within an Enterprise Architecture repository. We now have the academic context 
needed to examine the central methodological reference behind this unit.

## 3. Main capabilities

- **Inspect and diagnose value propositions:** analyze value-related elements and relationships, identify structural
  conditions for review, examine duplicate or inconsistently typed value propositions, and report cleanup candidates.
- **Create an enhanced value view:** assemble value propositions and related business concepts and relationships into
  an ArchiMate-oriented view.
- **Transform a BMC to ArchiMate:** detect a view named as a Business Model Canvas/BMC, extract its nine blocks and
  modeled connections, and generate semantic Value Proposition, Customer Interaction, and Core Capability views.
  The mapping uses ArchiMate business concepts and relationship heuristics informed by [1].
- **Generate a BMC draft from an ArchiMate model:** collect selected business-layer concepts and organize them into
  BMC blocks. The generated content is heuristic and requires business-owner review.
- **Draw and export a BMC graphic:** render BMC content from model elements as a graphic for review or editing.

The GUI launcher provides access to the analysis, view-creation, conversion, and testing scripts.
Individual scripts are also available in `scripts/`; mapping and generation helpers are in `lib/`.

## 4. Use and interpretation

Run the scripts inside Archi with jArchi and an open model. For BMC-to-ArchiMate conversion, name the source view so it
includes “Business Model Canvas” or “BMC”; the detector uses the view name to avoid matching unrelated diagrams.
Inspect the generated views and any diagnostic or cleanup suggestions before using them as architectural or business
decisions. In particular, generated model content is a structured starting point, not an automatically validated
business model.

## 5. Author and Copyright

**Author:** Ebrahim Pak

**Copyright:** © October 2026 Ebrahim Pak.

## 6. References

[1] E. Walters, “Modeling the Business Model Canvas with the ArchiMate® Specification: Using the ArchiMate 3.1
Specification to Model the Building Blocks of the Business Model Canvas,” The Open Group, Feb. 2020. [Online].
Available: https://publications.opengroup.org/w195.

[2] W. Engelsman, J. Gordijn, T. Haaker, M. van Sinderen, and R. Wieringa, “Quantitative Alignment of Enterprise
Architectures with the Business Model,” in *Conceptual Modeling: 40th International Conference, ER 2021*, Lecture
Notes in Computer Science, vol. 13011, pp. 189–198. Cham, Switzerland: Springer, 2021, doi:
10.1007/978-3-030-89022-3_16.

[3] A. Osterwalder and Y. Pigneur, *Business Model Generation: A Handbook for Visionaries, Game Changers, and
Challengers*. Hoboken, NJ, USA: John Wiley & Sons, 2010.

[4] L. O. Meertens, M. E. Iacob, L. J. M. Nieuwenhuis, H. Jonkers, M. J. van Sinderen, and D. Quartel, “Mapping the 
business model canvas to ArchiMate,” in Proceedings of the 27th Annual ACM Symposium on Applied Computing (SAC ’12), 
Riva del Garda, Italy, Mar. 2012, pp. 1694–1701, doi: 10.1145/2245276.2232049.

[5] M. E. Iacob, L. O. Meertens, H. Jonkers, D. A. C. Quartel, L. J. M. Nieuwenhuis, and M. J. van Sinderen, “From 
enterprise architecture to business models and back,” Software and Systems Modeling, vol. 13, no. 3, pp. 1059–1083, 
Jul. 2014, doi: 10.1007/s10270-012-0304-6.

[6] C. L. B. Azevedo, M. E. Iacob, J. P. A. Almeida, M. van Sinderen, L. Ferreira Pires, and G. Guizzardi, “Modeling 
resources and capabilities in enterprise architecture: A well-founded ontology-based proposal for ArchiMate,” 
Information Systems, vol. 54, pp. 235–262, Dec. 2015, doi: 10.1016/j.is.2015.04.008.

[7] W. Engelsman, J. Gordijn, T. Haaker, M. van Sinderen, and R. Wieringa, “Quantitative alignment of enterprise 
architectures with the business model,” in Conceptual Modeling: 40th International Conference, ER 2021, A. Ghose, J. 
Horkoff, V. E. Silva Souza, J. Parsons, and J. Evermann, Eds. Cham, Switzerland: Springer, 2021, pp. 189–198, 
doi: 10.1007/978-3-030-89022-3_16