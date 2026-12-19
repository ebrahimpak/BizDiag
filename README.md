<div align="center">

<h1>BizDiag</h1>

![Version](https://img.shields.io/badge/Version-2.0-blue.svg)

<h2>Enterprise Engineering, Architecture Intelligence & Artificial Intelligence for Digital Strategy & Automated Business Diagnostics</h2>

</div>
<br/>
<p align="center">
  <img src="images/BizDiag_Logo.png" alt="BizDiag Logo" width="300">
</p>

## I. BizDiag™

BizDiag™ is an open-source software suite that transforms ArchiMate® models into structured, analyzable data to support
Enterprise Architecture (EA) intelligence, Business–IT alignment analysis, Business Model Canvas (BMC) synthesis,
Intelligent EA Architecture Blueprint, Capability-Based Planning, and AI-infused architecture documentation. BizDiag™
is composed of modules that perform Enterprise Architecture automation, architecture intelligence, Business–IT alignment
analysis, business model analysis, EA client/server application architecture blueprints, and digital strategy support.
BizDiag™ is the open-source core of the open-core "BizDiag-Premium™".

<p align="center"><img src="images/bizdiag_gui.png" alt="BizDiag GUI entry point" width="100%"></p>

BizDiag™ extracts data from EA models, and transforms ArchiMate® models into structured, analyzable data that can be
queried, transformed, enriched with AI, and used to support architecture analysis and strategic decision-making [1].
Its decision-support role also relates to research on decision-support frameworks for collaborative networks [2].

A central principle of BizDiag™ is to make Enterprise Architecture information programmable. This makes it possible to
develop reusable automation around Enterprise Architecture models. Built around ArchiMate®, Archi, jArchi, GraalVM®,
GraalJS®, Java®, JavaScript®, databases, and AI integration, BizDiag brings software automation into the Enterprise
Architecture workflow. An Enterprise Architecture model should not merely describe an organization. It should be usable
as structured data for analysis, automation, decision support, and strategy.

---

## II. BizDiag-Premium™

BizDiag-Premium™ follows an open-core model, building upon the complete free and open-source BizDiag foundation
(this repository) while incorporating additional proprietary scripts, enhanced modules, and new digital strategy
capabilities. The Premium edition is not a separate or reduced product; it encompasses the full BizDiag open-source
core, complemented by functionality and modules developed specifically for its commercial offering. BizDiag-Premium™ 
also includes three online consultation and training sessions to help customers make the most of the suite's 
capabilities and apply Enterprise Engineering and Architecture Intelligence in their day-to-day corporate management.

<p align="center"><img src="images/bizdiag-premium_gui.png" alt="BizDiag GUI entry point" width="100%"></p>

BizDiag and BizDiag-Premium are two distinct editions of the BizDiag software suite, offering different levels of 
functionality and capabilities. While BizDiag provides the open-source foundation, BizDiag-Premium extends it with 
additional automation features, enhanced capabilities, optimized UX, and exclusive functionality designed to deliver 
greater value to Enterprise Architecture practitioners. Some modules share the same name across both BizDiag and 
BizDiag-Premium, but provide different levels of functionality.

> 🔒 **Capability Based Planning Modules: Premium Edition Functionality**
> 
> The `Capability-Based Planning` module in `BizDiag-Premium` includes a guided data-entry wizard that displays each 
> property name alongside its value field. Enter values directly in the wizard—no need to locate model elements 
> individually or use the Excel template. Now the user have three options for the data-entry step of CBP module: 
> data-entry through the Properties tab of the visually-selected elements; data-entry through the 
> automatically-generated Excel template; and data-entry directly in the supplied wizard of `CBP_Move_1_Setup.ajs` 
> sctipt. All three options are user-friendly. However, `BizDiag` only supports the first option, while `BizDiag-Premium` 
> provides users with all three options. The Excel template and wizard GUI provide users with a convenient, consolidated 
> interface for supplying the enterprise information required by the planning process, relieving them of much of the 
> cumbersome manual data-entry work within Archi and enabling them to take advantage of Excel's ease of use or rapid 
> data-entry through the wizard. The collected information can then be processed by the module's automation scripts to 
> populate the corresponding ArchiMate model elements and programmatically generate the required to-be architectural 
> views.

Beyond extending existing modules, BizDiag-Premium is intended to evolve into a broader digital strategy automation
suite. New modules will progressively expand its scope beyond enterprise architecture automation, addressing
complementary areas of digital strategy, strategic analysis, planning, and transformation. The intention is to provide
organizations with an increasingly integrated set of frameworks and methodologies that connect enterprise architecture 
insights with strategic decision-making and the practical planning of digital initiatives.

### II.i Reference Enterprise Models

In addition to the enhanced modules, BizDiag-Premium comprises a `ReferenceModels` subdirectory, which consists of EA 
models in ArchiMate format, designed specifically utilizing modern EA modeling and development mythodologies and 
frameworks, each of whose reference models represent a practical EA modeling framework. The `ReferenceModels` folder 
will be constantly updated, and more ArchiMate Reference Models will be added to it, each demonstrating a 
modern enterprise architecture modeling and developments framework and methodology. BizDiag-Premium users will receive 
all the new added reference enterprise models, regardless of the time of their payment.

<p align="center"><img src="images/Archielectro.png" alt="Archielectro Reference Enterprise Model, Capability-Based Planning" width="100%"></p>

“BizDiag-Premium™” is an umbrella product with high-end EA applications for specific EA modeling frameworks and 
methodologies. However, its core selling point, other than its industry-tested ***enhanced*** reasearch-dirven modules, 
is the inclusion of a wide variety of Enterprise architecture frameworks and methodologies. For instance, `Archielectro` 
is a real-world reference enterprise model, designed based on CBPEA, leveraging all the aspects of Capability-based 
planning enterprise architecture modeling, applied on an electronics components online retailer. Archielectro reference 
model could be dovetailed with BizDiag-Premium's`Capability_Based_Planning` script module, in s straightforward manner, 
providing enterprise architects, stakeholders, and digital strategists with a practical reference for exploring, 
demonstrating, and applying capability-based planning within an enterprise.

#### II.i.a Archielectro — CBPEA Reference Enterprise Model

**Archielectro** is a reusable ArchiMate-based reference enterprise model included in **BizDiag-Premium**.

Representing a simulated electronics retail enterprise, Archielectro provides an integrated enterprise architecture 
foundation for demonstrating, testing, and exploring BizDiag's automation and intelligence capabilities. Archielectro is 
a fictitious reference enterprise designed to represent a realistic small-to-medium-sized online electronics retail 
business. ArchiElectro reference model lives in the `ReferenceModels` directory of BizDiag-Premium. and is accessible 
through the executable `BizDiag-Premium-GUI.ajs`.

Although the enterprise, its identity, and its organizational representation are fictional, its business characteristics, 
operational practices, processes, information structures, and architectural scenarios are grounded in actual business
observations and real-world data.

The model is constructed to reflect plausible business operations and organizational circumstances rather than an 
entirely hypothetical or purely illustrative scenario. Certain details have been adapted, generalized, or simulated to 
create a coherent and reusable reference enterprise while avoiding the representation of any specific real-world 
organization.

The reference model is intended for demonstration, experimentation, testing, and as a foundation for exploring 
BizDiag-Premium capabilities. It should not be interpreted as the architecture or operational representation of an 
existing company, but the Capability-based planning architecture, leveraged in its development, could be utilized as a 
real-life SMS enterprise architecture development, based on its business capabilities.

Unlike isolated demonstration diagrams, Archielectro is structured as an integrated ArchiMate model. Its business, 
application, and technology architecture elements provide a reusable foundation for multiple BizDiag-Premium modules and 
future industry-specific intelligence capabilities.

> **🔒 Reference Models — Availability and Licensing**
> 
> Archielectro and other reference Enterprise Architecture models are exclusively available in the private 
> **BizDiag-Premium** repository and are distributed under its Commercial Proprietary License. They are not included in 
> the public BizDiag distribution.

### II.ii EA6 — Cube Framework

BizDiag-Premium also introduces the **EA6 Cube Framework**, a proprietary Enterprise Architecture framework module
developed for a structured, multidimensional view of EA practice. The framework brings an additional strategic
perspective to the Premium edition, complementing the enhanced BizDiag modules and reference enterprise models with
a focused approach to enterprise architecture assessment and transformation.

<p align="center"><img src="images/E6Cube.png" alt="E6 Cube Framework for Holistic Enterprise Architecture" width="100%"></p>

The EA6 Cube Framework is designed to provide a structured, multidimensional view of enterprise architecture practice. 
It is based on the EA6 Cube concept, which organizes enterprise architecture into different domains, each representing a 
critical aspect of enterprise architecture. The framework is intended to support architects and decision-makers in 
assessing and transforming their enterprise architecture. The EA6 Cube Framework is an exclusive BizDiag-Premium 
capability and is not included in the public BizDiag distribution.

> **🔒 EA6 Cube — Additional Research Foundations**
>
> Beyond the cited references, the extended development of **EA6 Cube Framework** draws upon specialized academic 
> research, advanced ontological foundations, and metamodel engineering studies. Further references and methodological 
> foundations are reserved for the private **BizDiag-Premium** development documentation.

### II.iii Complimentary Enterprise Architecture Consultation

Every purchase of BizDiag-Premium™ includes 7 hours of online Enterprise Architecture consultation with the developer, 
providing professional guidance and insights to help you get the most out of BizDiag-Premium. This consultation is 
available to customers worldwide, regardless of their location.

The consultation is delivered through three online sessions, focusing on helping you use BizDiag-Premium more 
effectively, become familiar with its features and capabilities, address your specific Enterprise Architecture needs, 
and get the greatest practical value from the software suite.

> **🔒 BizDiag-Premium™ Exclusive — Complimentary Enterprise Architecture Consultation & Training**
>
> Every BizDiag-Premium™ purchase includes **7 hours of online Enterprise Architecture consultation and training** with 
> the developer, at no additional cost. Available worldwide, this exclusive benefit is **not included with the free 
> BizDiag license**.

---

## Table of Contents

- [1. BizDiag-Premium](#1-bizdiag-premium-customized-enterprise-architecture-intelligence)
- [2. Overview](#2-overview)
- [3. Research Foundation](#3-research-foundation)
    - [3.1 Research Foundation](#31-research-foundation)
    - [3.2 Learning Resources](#32-learning-resources)
- [4. Key Capabilities](#4-key-capabilities)
    - [4.1 Business_IT_Alignment](#business-it-alignment)
        - [Detailed documentation](Business_IT_Alignment/BUSINESS-IT_ALIGNMENT_DOCUMENTATION.md)
        - [4.1.1 A Business–IT Alignment/Misalignment Analysis](#business-it-alignment-analysis)
        - [4.1.2 Business-IT Alignment Research Methodology](#business-it-alignment-research-methodology)
    - [4.2 ClientServer_DB: Client/Server and Data Integration Modules](#clientserver-db)
        - [4.2.1 DB_Log](#clientserver-db-log)
        - [4.2.2 GraalJS_ClientServer_Template](#clientserver-db-graaljs-clientserver-template)
        - [4.2.3 GraalJS_Element_RESTLogger](#clientserver-db-graaljs-element-restlogger)
        - [4.2.4 GraalJS_NIOLoggerServer](#clientserver-db-graaljs-niologgerserver)
        - [4.2.5 Java_DBLoggerServer](#clientserver-db-java-dbloggerserver)
    - [4.3 UML Module](#uml-module)
        - [Detailed documentation](UML/UML_MODULE_DOCUMENTATION.md)
    - [4.4 DocMaker Module](#docmaker-module)
        - [Detailed documentation](DocMaker/DOCMAKER_DOCUMENTATION.md)
    - [4.5 Capability-Based Planning](#capability-based-planning)
        - [Detailed documentation](Capability_Based_Planning/CBP_SUITE_DOCUMENTATION.md)
        - [4.5.1 CBP Data-Entry Properties and Values](#cbp-data-entry-properties-and-values)
    - [4.6 BizModelCanvas](#bizmodelcanvas)
        - [Detailed documentation](BizModelCanvas/BIZMODELCANVAS_DOCUMENTATION.md)
        - [4.6.1 A Business Model Canvas Generation & Analysis](#business-model-canvas-generation--analysis)
- [5. Why ArchiMate & jArchi?](#5-why-archimate--jarchi)
- [6. Technology Stack](#6-technology-stack)
- [7. Data Flow](#7-data-flow)
- [8. Modular Architecture](#8-modular-architecture)
- [9. Extensibility](#9-extensibility)
- [10. Deployment Capabilities](#10-deployment-capabilities)
- [11. Intended Users](#11-intended-users)
- [12. Example Use Cases](#12-example-use-cases)
    - [12.1 Enterprise Architecture Assessment](#121-enterprise-architecture-assessment)
    - [12.2 Business–IT Alignment](#122-businessit-alignment)
    - [12.3 Architecture Data Analysis](#123-architecture-data-analysis)
    - [12.4 AI-Generated Documentation](#124-ai-generated-documentation)
    - [12.5 Business Model to Architecture](#125-business-model-to-architecture)
    - [12.6 Architecture Reporting](#126-architecture-reporting)
    - [12.7 Custom Architecture Automation](#127-custom-architecture-automation)
- [13. Installation](#13-installation)
- [14. Model Input](#14-model-input)
- [15. Repository Structure](#15-repository-structure)
- [16. Open Source & Commercial Services](#16-open-source--commercial-services)
- [17. Design Principles](#17-design-principles)
    - [17.1 Model as Data](#171-model-as-data)
    - [17.2 Automation First](#172-automation-first)
    - [17.3 Open Architecture](#173-open-architecture)
    - [17.4 Practical Intelligence](#174-practical-intelligence)
    - [17.5 Human-in-the-Loop](#175-human-in-the-loop)
    - [17.6 Modular Design](#176-modular-design)
    - [17.7 Technology Independence](#177-technology-independence)
- [18. Current Scope](#18-current-scope)
- [19. Roadmap](#19-roadmap)
- [20. Contributing](#20-contributing)
- [21. Citing BizDiag](#21-citing-bizdiag)
    - [21.1 APA](#211-apa)
    - [21.2 MLA](#212-mla)
    - [21.3 Chicago](#213-chicago)
    - [21.4 IEEE](#214-ieee)
- [22. License](#22-license)
- [23. Project](#23-project)
- [24. Related Documentation](#24-related-documentation)
- [25. Disclaimer](#25-disclaimer)
- [26. Author](#26-author)
- [27. References](#27-references)

---

## 1. **BizDiag-Premium: Customized Enterprise Architecture Intelligence**

**BizDiag-Premium** is the private, commercial edition of BizDiag for organizations that need more than an
open-source toolkit: they need **an architecture solution tailored to their enterprise, their language, their
systems, and their strategic priorities**. It combines the full BizDiag approach with customer-specific configuration,
delivery expertise, and an actionable outcome: **an Intelligent Enterprise Architecture Model** documented in
ArchiMate®.

BizDiag-Premium extends every module to the customer's operating context. This includes:

- **Localized delivery in the customer's language**, including interfaces, reports, and supporting documentation,
  so architecture teams and stakeholders can use BizDiag more effectively.
- **Enhanced Capability-Based Planning**, including structured data entry through automatically generated Excel
  workbooks, simplifying collection, validation, review, and reuse of planning information.
- **Customized CLI modules for distributed client/server and database architectures**, aligned with the customer's
  actual technology, integration, security, communication, and deployment requirements.
- **Extensible client and server models** that can be adapted and expanded for customized distributed systems,
  including organization-specific services, connections, data flows, and infrastructure patterns.
- **Enterprise Architecture modeling and delivery**, with the output represented in ArchiMate and consolidated as
  a tailored enterprise intelligence asset rather than a collection of disconnected diagrams.

**The strategic value is that BizDiag-Premium converts an organization's architecture information into a
decision-ready, localized, and maintainable intelligence model.** It connects existing capabilities to the customer's
real models and systems while preserving human judgment, architectural governance, and organizational knowledge.

For purchasers, the value is not only BizDiag-Premium itself. It is the complete package of **configuration,
customization, enterprise modeling, ArchiMate output, and an enriched Intelligent Enterprise Architecture Model**
that supports analysis, communication, modernization planning, Business–IT alignment, and informed strategic decisions.

---

## 2. **Overview**

Enterprise Architecture models often contain a significant amount of valuable organizational knowledge, but that 
information can remain difficult to analyze systematically.

BizDiag addresses this by treating the architecture model as structured data rather than only as a visual diagram. 
Automated analysis identifies suspicious structures, while architects and stakeholders determine their actual 
significance and appropriate remedies. This briefly states BizDiag's philosophy and the importance of the "human in the 
loop" maxim.

The general workflow is:

```
ArchiMate Model
      │
      ▼
BizDiag modules
      ├── BizModelCanvas
      │   ├── BizModelCanvas-GUI-EN.ajs
      │   └── scripts
      │       ├── Analyze Model for Value Proposition.ajs
      │       ├── Cleanup Value Propositions.ajs
      │       ├── convertBMCtoArchiMate.ajs
      │       ├── Create Enhanced Value View.ajs
      │       ├── Debug View and Model.ajs
      │       ├── Deep Model Intelligence.ajs
      │       ├── Detect Duplicate Value Propositions.ajs
      │       ├── Diagnose Value Proposition Structure.ajs
      │       ├── Draw BMC Graphic.ajs
      │       ├── Generate BMC from Model.ajs
      │       └── Test Relationship Types.ajs
      ├── Business_IT_Alignment
      │   ├── BusinessITAlignment_EN.ajs
      ├── Capability_Based_Planning
      │   ├── CBP_Move_1_Setup.ajs
      │   ├── CBP_Continue_Moves_2_to_7.ajs
      │   └── lib
      │       ├── CBP_Assessment_Engine.js
      │       ├── CBP_Capability_Discovery.js
      │       ├── CBP_Improvement_Tables.js
      │       ├── CBP_Model_Inputs.js
      │       ├── CBP_Ollama_Worker.js
      │       ├── CBP_Run_State.js
      │       ├── CBP_Strategic_Importance_Maturity_Diagrams.js
      │       └── CBP_View_Generator.js
      ├── ClientServer_DB
      │   ├── DB_Log
      │   │   ├── ArchiModelDumper.ajs
      │   │   ├── archi_external_sync.mv.db
      │   │   ├── pom.xml
      │   │   ├── Running.txt
      │   │   └── src\main\java\ArchiJDBC
      │   │       ├── H2JdbcProcessor_EN.java
      │   │       └── H2ConsoleLauncher.java
      │   ├── GraalJS_ClientServer_Template
      │   │   ├── log_click.ajs
      │   │   ├── nio_interop_client.ajs
      │   │   └── nio_interop_server.js
      │   ├── GraalJS_Element_RESTLogger
      │   │   ├── CreateDB.sql
      │   │   ├── GraalJSRESTClient.ajs
      │   │   ├── GraalJSRESTServer.js
      │   │   ├── h2-2.4.240.jar
      │   │   └── running.txt
      │   ├── GraalJS_NIOLoggerServer
      │   │   ├── log_click.ajs
      │   │   ├── nio_interop_client.js
      │   │   ├── nio_interop_server.js
      │   │   ├── pom.xml
      │   │   ├── running.txt
      │   │   ├── h2~mysql_migration/
      │   │   ├── lib/
      │   │   └── src/main/java/com/bizdiag
      │   │       └── NioInteropLauncher.java
      │   └── Java_DBLoggerServer
      │       ├── database.sql
      │       ├── h2-2.4.240.jar
      │       ├── log_click.ajs
      │       ├── nio_interop_client.js
      │       ├── pom.xml
      │       ├── Running.txt
      │       └── src/main/java/com/archi
      │           └── NioInteropServer.java
      ├── DocMaker
      │   ├── AI_Element_DocMaker_EN.ajs
      │   ├── AI_View_DocMaker_EN.ajs
      │   ├── AI_REST_JSON.js
      │   ├── Mark_it_Down.ajs
      │   ├── Ollama_Olalla.ajs
      │   └── DOCMAKER_DOCUMENTATION.md
      ├── UML
      │   ├── Application_View_to_UML.ajs
      │   └── sendToAI.js
      ▼
Architecture Intelligence and decision support
```

BizDiag is designed as a modular suite. Individual capabilities can be used independently, while multiple components can 
be combined to create organization-specific Enterprise Architecture workflows.

**What Makes BizDiag Different?**

BizDiag is a research-driven software suite designed to empower enterprise architects by translating academic 
research, authoritative white papers, and author's original ideas into practical tools and methods for enterprise 
architecture analysis, modeling, diagnostics, and decision support. Rather than focusing solely on automating 
operations on ArchiMate models, BizDiag brings together multiple research-informed capabilities that address 
different aspects of enterprise architecture practice. By combining established theoretical foundations with 
original contributions and executable open-source solutions, BizDiag seeks to bridge the gap between academic 
knowledge and the practical challenges faced by enterprise architects.

---

## 3. Research Foundation & Learning Resources

<a id="research-foundation"></a>
### 3.1 **Research Foundation**

BizDiag draws on information-systems research methods [3] and Design Science Research [4], alongside research on
Enterprise Architecture analysis approaches and IT governance [5-6] and practice-based enterprise coherence [7].
The Business–IT Alignment module is informed by strategic and operational Business–IT alignment studies [8-14]
and research on misalignment symptom detection [15-17]. The UML module's view-oriented and cross-notation
context draws on software architecture views and ArchiMate/UML guidance [18-20]. BizModelCanvas builds on
research into modeling the Business Model Canvas with ArchiMate and aligning enterprise architecture with business
models [21-22], as well as value proposition design [23]. These sources inform the modules' research context; the
implementations and assessment methodology are original work by the author. A forthcoming white paper will
elaborate on the methodology and its research contributions.

<a id="learning-resources"></a>
### 3.2 **Learning Resources**


#### 3.2.1 Learning Resources – JCodices: Enterprise Architecture Automation

[JCodices](https://www.youtube.com/@JCodices) is an ongoing educational initiative focused on software development, 
Enterprise Architecture intelligence and automation, analysis of the research underlying EA intelligence, digital 
strategy foundations, Business Model formulation, and the development of AI-infused Enterprise Architecture applications.

The YouTube channel provides practical educational content on Enterprise Architecture Automation and Intelligence. Its
main topics deal with jArchi scripting, Java and GraalJS development, ArchiMate language, Developing AI-Infused EA
Applications, Intelligent Business Model Generation scripting, and theoretical concepts of Digital Strategy. The aim of 
this YouTube channel is to provide modern and detailed learning materials for the development of digital strategy 
applications, and achieving digital transformation through Intelligent Enterprise Architecture.

It is noteworthy to emphasize that the upcoming videos will explore the theoretical foundations of digital strategy too, 
bridging academic concepts with practical industry applications. These topics will provide you with the knowledge and 
perspectives needed to understand how digital technologies can be strategically leveraged to create meaningful business 
applications, drive innovation, and deliver tangible business value.

My aim is to equip you with both academic insights and industry-based knowledge, combining theoretical understanding 
with practical experience. I am particularly keen on helping you develop not only the technical skills to build digital 
solutions but also the strategic thinking required to ensure that these solutions address genuine business needs and 
contribute to organizational objectives.

<table width="100%" style="table-layout: fixed;">
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>Unit 01 – Introducing jArchi: Archi's GraalJS Scripting plugin</strong>
      <br><br>
      <a href="https://www.youtube.com/watch?v=ujlcxfSuajA">
        <img src="https://img.youtube.com/vi/ujlcxfSuajA/mqdefault.jpg"
             alt="Unit 01 – Introducing jArchi" width="180">
      </a>
    </td>
    <td width="50%" align="center" valign="top">
      <strong>Unit 02 – An Introduction to jArchi API – GraalJS – SWT/JFace</strong>
      <br><br>
      <a href="https://www.youtube.com/watch?v=xnVvNU5-Er0">
        <img src="https://img.youtube.com/vi/xnVvNU5-Er0/mqdefault.jpg"
             alt="Unit 02 – jArchi API, GraalJS, SWT/JFace" width="180">
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>Unit 03 – Business Model Intelligence: BizModelCanvas Suite</strong>
      <br><br>
      <a href="https://www.youtube.com/watch?v=ZQY8F2PGBE8">
        <img src="images/JCodices_Unit03.png"
             alt="Unit 03 – Business Model Intelligence: BizModelCanvas Suite" width="180">
      </a>
    </td>
  </tr>
</table>

*More educational units are planned as part of this ongoing course.*

Explore more content on the [JCodices YouTube channel](https://www.youtube.com/@JCodices).


---

## 4. Key Capabilities


<a id="business-it-alignment"></a>
### 4.1 **Business_IT_Alignment**

<p align="center"><img src="images/Business_IT_Alignment.png" alt="Business-IT Alignment module" width="100%"></p>

> **Detailed documentation:** [Business-IT Alignment and Misalignment Detection](Business_IT_Alignment/BUSINESS-IT_ALIGNMENT_DOCUMENTATION.md)

```text
Business_IT_Alignment/
├── BusinessITAlignment_EN.ajs
├── BUSINESS-IT_ALIGNMENT_DOCUMENTATION.md
└── img/
    ├── labelPic.png
    └── sellIcon.png
```

| Script | Description |
|---|---|
| `BusinessITAlignment_EN.ajs` | Performs the Business–IT alignment/misalignment assessment through jArchi, applies the configurable EA finding catalogue, generates the interactive report, and exports CSV/Excel results. |

<a id="business-it-alignment-analysis"></a>
#### 4.1.1 A Business–IT Alignment/Misalignment Analysis

BizDiag's Business_IT_Alignment module includes analysis capabilities intended to help architects investigate
relationships between business and IT architecture [7-14]. This module has leveraged the previously-conducted studies on
the Business–IT alignment research methodology, mostly the studies by Őri and Szabó. However, my analysis and 
utilized technology stack drastically differ from those used by the mentioned researchers. Unlike approaches that
rely on Schematron/XPath-style rule-based validation, BizDiag’s Business–IT Alignment module employs a five-stage
analysis methodology implemented using jArchi, GraalJS, and JSON-based rules. Its methodology draws on the three 
cycles of Hevner et al.’s Design Science Research framework: the **Relevance Cycle**, which connects the 
assessment to practical EA alignment concerns; the **Design Cycle**, which supports the development and 
application of a literature-informed catalogue of misalignment symptoms; and the **Rigor Cycle**, which grounds 
symptom selection and classification in established academic literature. Together, these cycles inform the 
module’s systematic identification, classification, and assessment of Business–IT misalignments [3-4, 15-17].

The analysis can identify structural conditions that may indicate potential Business–IT alignment issues. 
Detected conditions can be classified according to configurable severity levels such as:

- Low
- Medium
- High
- Critical

These classifications should be interpreted as analytical indicators rather than automatic business judgments.

BizDiag does not claim that an automatically detected condition is necessarily a business problem. Its purpose is
to identify conditions that architects and decision-makers can investigate further. This approach can help 
architecture teams systematically examine areas such as:

- Business capabilities and supporting applications
- Business services and application services
- Application dependencies
- Technology dependencies
- Missing or weak architectural relationships
- Potentially unsupported business structures


<a id="business-it-alignment-research-methodology"></a>
#### 4.1.2 Business-IT Alignment Research Methodology

The Business-IT Alignment module implements a five-phase Enterprise Architecture (EA) assessment process, conceptually based on extensive conducted research. This module is grounded in original research conducted by the Ebrahim Pak (2026).The five main phases are as follows [3-4, 15-17]:

- **Phase 1**: Preliminary Review — The assessment is organized around six core EA domains:
  Strategy (core-based on paper 1: S.01–S.10, supplementary-based on paper 2: STR.61–STR.67),
  Business Process (B.11–B.20), Data Governance (D.21–D.30), Application Portfolio (A.31–A.40),
  Technology Infrastructure (T.41–T.48), and Cross-Layer Alignment (X.49–X.60). The script
  inspects modeled elements and relationships in these domains. Additional Operational and
  Semantic checks and artifact-framework checks extend the core code families [15-17].


- **Phase 2**: Malfunctioning-Area Analysis — The script applies rules to the model’s elements,
  relationships, and—where needed—declared properties to identify potential alignment gaps.
  Findings use several code patterns, including S.01, STR.61, SEM.03, and ABF.S.12; the prefix
  identifies a rule family, and the number identifies the check.


- **Phase 3**: Symptom Categorization — Each finding is associated with catalogue metadata: its EA
  aspect, severity (CRITICAL, HIGH, MEDIUM, or LOW), description, and analyzability classification.
  Some framework-related catalogue entries also include research mappings.


- **Phase 4**: Analyzability and Severity Filtering — The catalogue distinguishes checks marked
  analyzable from those marked non-analyzable, such as checks that may depend on metadata or
  modeling context. This flag is a classification, not a guarantee that every analyzable check
  is determined by relationships alone. In the script, non-analyzable findings are included by 
  default, and the minimum severity is LOW; the report controls allow filtering.


- **Phase 5**: Assessment and Reporting — Findings are summarized by severity and aspect, shown in
  the interactive report, and exported to CSV and Excel. The script also records finding codes
  and notes on affected model elements and applies severity-based visual colors.

Therefore, each finding captures a misalignment JSON object as follows:

```json
{
"elementId": "arch-123",   
"elementName": "Order Processing",   
"elementType": "BusinessProcess",   
"code": "B.13",   
"severity": "HIGH",   
"desc": "Process without application support",   
"documentation": "No Application Service linked",
"analyzable": true,   
"aspect": "derivedAspect"
}
```


### 4.2 **ClientServer_DB**: Client/Server and Data Integration Modules

<a id="clientserver-db"></a>

`ClientServer_DB/` groups related components that extract architecture data from ArchiMate models and make it available
through client/server workflows, REST or TCP communication, JSON/JSONL exports, and H2 databases. The following five 
submodules are categorized under the rubric of `ClientServer_DB`, providing a range of data-extraction, transport, and 
storage capabilities, which could be utilized as blueprints for building more complex client/server applications or for 
integrating enterprise architecture data into other software applications. By clicking `ClientServer_DB` tab in 
`BizDiag-GUI` script, users can access the following five submodules, through their corresponding nested tabs:

<a id="clientserver-db-log"></a>
#### 4.2.1 DB_Log
<p align="center"><img src="images/DB_Log.png" alt="DB_Log [JDBCLog] module" width="100%"></p>

```
DB_Log/
├── ArchiModelDumper.ajs
├── archi_external_sync.mv.db
├── pom.xml
├── Running.txt
├── src/main/java/ArchiJDBC/
│   ├── H2JdbcProcessor_EN.java
│   └── H2ConsoleLauncher.java
├── ArchiSyncDump/
└── img/
```

| Script or application | Description |
|---|---|
| `ArchiModelDumper.ajs` | Extracts selected ArchiMate model data and sends it to the JDBC-backed database workflow. |
| `H2JdbcProcessor_EN.java` | Loads the architecture data into H2 and provides JDBC database-processing and analysis support. |
| `H2ConsoleLauncher.java` | Starts H2 and opens the H2 web console so users can inspect and query the extracted architecture data using SQL. |

DB_Log can transform architecture information into structured data suitable for programmatic analysis. Architecture 
data can be loaded into an in-memory database, like the utilized H2 database, or any other relational database systems, 
and queried using SQL, in a Java Swing GUI.

Moreover, the H2ConsoleLauncher.java runs the H2 database and opens the H2 console in a web browser, receiving the set
credentials, allowing users to query the architecture data using SQL, through a web interface.

The high-level structure of the DB_Log workflow is as follows:

```
ArchiMate Model
        │
        ▼
Architecture Data Extraction
        │
        ▼
Structured Data
        │
        ▼
H2 Database / Java GUI
        │
        ▼
SQL Analysis
        │
        ▼
Enterprise Architecture Insights
```

This makes it possible to apply familiar data-analysis techniques to Enterprise Architecture information.

Potential applications include:

- Dependency analysis
- Element inventories
- Relationship analysis
- Architecture metrics
- Custom queries
- Data validation
- Automated reporting
- Organization-specific analytical models

<a id="clientserver-db-graaljs-clientserver-template"></a>
#### 4.2.2 GraalJS_ClientServer_Template

This is a client/server template for Archi. The client is a jArchi script, while the server is a GraalJS application
with JavaScript outer structure and Java inner structure. The example is a time-server/time-client application that
demonstrates writing both jArchi code and non-jArchi code in distinct GraalJS environments within one codebase. Although
the server could be implemented in vanilla Java, this design demonstrates using different GraalJS dialects in one
project and is useful where a uniform language is preferred or required.

Its NIO-based TCP server uses Java's non-blocking I/O architecture: a `ServerSocketChannel` accepts connections and a
`Selector` monitors connection events. A single event loop registers client channels for reads, receives their payloads,
and prints the UTF-8 text when a client closes its connection. This event-driven design avoids a separate thread per
client and provides a basis for connection-management and lightweight TCP integration examples.

<a id="clientserver-db-graaljs-element-restlogger"></a>
#### 4.2.3 GraalJS_Element_RESTLogger

```text
GraalJS_Element_RESTLogger/
├── CreateDB.sql
├── GraalJSRESTClient.ajs
├── GraalJSRESTServer.js
├── h2-2.4.240.jar
└── running.txt
```

| Script | Description |
|---|---|
| `GraalJSRESTClient.ajs` | Extracts model-element data in jArchi and sends it to the GraalJS REST server. |
| `GraalJSRESTServer.js` | Receives REST requests and stores the submitted architecture data in H2 for later analysis. |

This module pairs `GraalJSRESTClient.ajs` with `GraalJSRESTServer.js`. The jArchi client sends extracted model-element
data to the GraalJS REST server, which records the received data in H2 for later analysis.

<a id="clientserver-db-graaljs-niologgerserver"></a>
#### 4.2.4 GraalJS_NIOLoggerServer

```text
GraalJS_NIOLoggerServer/
├── log_click.ajs
├── nio_interop_client.js
├── nio_interop_server.js
├── pom.xml
├── running.txt
├── h2~mysql_migration/
├── lib/
├── src/main/java/com/bizdiag/
│   └── NioInteropLauncher.java
└── target/
```

| Script or application | Description |
|---|---|
| `log_click.ajs` | Runs in Archi/jArchi and forwards selected element click events to the JavaScript transport client. |
| `nio_interop_client.js` | Receives element event payloads and sends them to the standalone NIO logger server over TCP. |
| `nio_interop_server.js` | Runs the NIO selector loop and writes received architecture data to H2 and JSONL. |
| `NioInteropLauncher.java` | Starts the GraalJS/Java launcher for the standalone NIO logging server. |

This module exports element information for further analysis and integration. Its click-dumper client,
`nio_interop_client.js`, receives element click events in Archi and writes them to both an H2 database and a JSONL file.
The server runs a non-blocking NIO selector loop outside Archi/jArchi; logging uses JDBC and file I/O in the event loop.
Connections are handled without a dedicated thread per client; synchronous database and file operations can briefly
pause the event loop. The data flow is `log_click.ajs` → `nio_interop_client.js` → `nio_interop_server.js` → H2 and
JSONL. JSONL supports AI pipelines, data processing, machine learning, large-scale architecture analysis, external-tool
integration, and marketing use cases. The extracted data can also be converted or imported into spreadsheet tools for
architecture reviews, reporting, data inspection, stakeholder analysis, and further processing with common business
tools.

<a id="clientserver-db-java-dbloggerserver"></a>
#### 4.2.5 Java_DBLoggerServer

```text
Java_DBLoggerServer/
├── database.sql
├── h2-2.4.240.jar
├── log_click.ajs
├── nio_interop_client.js
├── pom.xml
├── Running.txt
├── src/main/java/com/archi/
│   └── NioInteropServer.java
└── target/
```

| Script or application | Description |
|---|---|
| `log_click.ajs` | Captures selected element metadata in Archi/jArchi and sends it to the transport adapter. |
| `nio_interop_client.js` | Decodes or prepares the received Base64 payload and transmits it to the Java TCP server. |
| `NioInteropServer.java` | Runs the standalone vanilla-Java NIO server and stores logged element metadata in H2. |

This module connects a jArchi client to a standalone Java server for database-backed logging. The client sends selected
element metadata as Base64 through `log_click.ajs`; the `nio_interop_client.js` transport adapter decodes the payload
and sends it over TCP to `NioInteropServer.java`. The server runs outside Archi and jArchi as a vanilla Java program,
providing a deployment option for environments that require a pure-Java server rather than a GraalJS runtime. These
examples illustrate client/server integration patterns for enterprise applications [24].

<a id="uml-module"></a>
### 4.3 UML Module

<p align="center"><img src="images/uml_1.png" alt="UML module" width="100%"></p>

> **Detailed documentation:** [UML-Inspired View Module](UML/UML_MODULE_DOCUMENTATION.md)

```text
UML/
├── Application_View_to_UML.ajs
├── sendToAI.js
└── UML_MODULE_DOCUMENTATION.md
```

| Script | Description |
|---|---|
| `Application_View_to_UML.ajs` | Transforms a selected ArchiMate Application View into a UML-inspired view and optionally requests Ollama semantic enrichment. |
| `sendToAI.js` | Provides the HTTP client used by the UML transformation script to query the local Ollama runtime. |

Unlike Archi, which is primarily dedicated to ArchiMate modeling, Modelio software supports multiple modeling languages, 
including UML and ArchiMate. Since version 3.6, Modelio has supported dedicated ArchiMate subprojects that can coexist 
with UML subprojects within the same model. ArchiMate modeling was introduced through a free, dedicated plug-in and has 
continued to be provided as an installable extension in subsequent versions. Although Modelio’s UML Profiles provide a 
UML/ArchiMate lightweight, flexible, and dynamic shared mechanism for extending UML meta-classes through stereotypes and
tagged values, they should not be confused with the dedicated ArchiMate metamodel. By utilizing this mechanism, a UML 
developer can apply the profile on an existing model, even if the developer is in the middle of a project, the developer
can use the other extension, ArchiMate. Archi, by contrast, does not natively support UML and is not designed to provide 
UML modeling through its plug-in ecosystem [19, 25].

<p align="center"><img src="images/uml_2.png" alt="ArchiMate to UML-like notation module" width="100%"></p>

As it is evident from the above two figures, the conversion of the ArchiMate view into the UML-like view can help
analysts examine the same enterprise architecture from different perspectives. For example, business processes,
supporting services, applications, and their dependencies become easier to distinguish, which can support business
diagnostics, application rationalization, business–IT alignment, and digital transformation planning.

Therefore, the UML module complements BizDiag's business diagnostics and digital strategy capabilities by providing
alternative UML-like representations of ArchiMate views. By overcoming Archi's lack of native multi-metamodel support,
it enables architectural information to be visualized from different modeling perspectives, facilitating the
interpretation, communication, and analysis of business structures, processes, systems, and their relationships. This
contributes to a more flexible understanding of the enterprise architecture landscape, supporting business diagnostics,
business–IT alignment, and informed digital strategy development.

The UML module's main script is `Application_View_to_UML.ajs`, a jArchi script that transforms the selected
application-layer views into new views using UML-like notation instead of ArchiMate notation. It is an AI-infused
UML-like view generation script designed for architectural transformation and semantic enrichment. The script does not
generate idiomatic UML, but instead it generates a UML-inspired component-diagram view from the selected ArchiMate
Application View.

`Application_View_to_UML.ajs`
converts the currently selected ArchiMate view into a new UML-style view displayed directly in Archi’s Models panel.
The script uses Ollama through `sendToAI.js` to semantically analyze each element and generate more informed UML
stereotypes and enriched documentation. It reads a user-selected source view—typically a Phase C -
Information Systems Architecture view—extracts application-layer concepts and relationships, and creates a new Archi 
view using UML-style diagram notation enhanced with AI-generated semantic classifications.

**UML Module Research Methodology**

Kruchten’s 4+1 model informs the module’s view-oriented architectural context, while Open Group guidance informs its
ArchiMate/UML cross-notation context [18-20]. The script does not implement the complete 4+1 model or a formal
ArchiMate-to-UML transformation: it creates a UML-inspired, component-style ArchiMate view, optionally enriched with
AI-suggested semantic annotations.


<a id="docmaker-module"></a>
### 4.4 DocMaker Module

<p align="center"><img src="images/DocMaker.png" alt="DocMaker module" width="100%"></p>

> **Detailed documentation:** [DocMaker Module](DocMaker/DOCMAKER_DOCUMENTATION.md)

```text
DocMaker/
├── AI_Element_DocMaker_EN.ajs
├── AI_View_DocMaker_EN.ajs
├── AI_REST_JSON.js
├── Ollama_Olalla.ajs
├── Mark_it_Down.ajs
└── DOCMAKER_DOCUMENTATION.md
```

| Script | Description |
|---|---|
| `AI_Element_DocMaker_EN.ajs` | Generates AI-infused documentation for a selected ArchiMate element. |
| `AI_View_DocMaker_EN.ajs` | Generates AI-infused documentation for a selected ArchiMate view. |
| `AI_REST_JSON.js` | Handles Ollama REST communication, JSON payloads, element context, and persistent JSON output. |
| `Ollama_Olalla.ajs` | Orchestrates model selection and local Ollama request handling for DocMaker. |
| `Mark_it_Down.ajs` | Formats AI-generated output as Markdown and writes it through Java NIO.2 file operations. |

This module consists of `AI_View_DocMaker_EN.ajs`,
`AI_Element_DocMaker_EN.ajs`, `AI_REST_JSON.js`,
`Ollama_Olalla.ajs`, and `Mark_it_Down.ajs`.
The DocMaker module is organized into three principal layers. First, the jArchi layer
operates inside Archi and consists of the element and view documentation scripts, which extract ArchiMate element
and view metadata in response to user selection and coordinate processing through Ollama_Olalla.ajs. Second,
the communication abstraction layer, implemented in pure JavaScript through `AI_REST_JSON.js`, serializes enterprise 
architecture data to JSON payloads, manages HTTP POST requests to a local Ollama endpoint, saves AI-generated responses 
to persistent JSON documentation files, and tracks element context (element ID, name, type, view name, and timestamps).   
This design decouples model extraction from AI inference and supports loose coupling between the two functions. Third, 
the Ollama runtime executes outside Archi on the user's local machine, hosting LLMs that process documentation requests 
without cloud dependencies, external API keys, or exposure of sensitive architecture data to remote services.
Post-processing is performed by `Mark_it_Down.ajs`, which formats AI-generated output as structured Markdown and uses 
Java NIO.2 APIs for reliable file-system operations. Overall, this architecture emphasizes data privacy, reduced 
operational cost, offline functionality, and extensibility, allowing organizations to replace underlying LLMs or
integrate alternative AI runtimes without modifying the core enterprise architecture extraction
logic. Its use of AI with Java-based enterprise development reflects a broader area of work on applying generative AI
to enterprise Java [26].


```
===========================================================
          DocMaker Module: Architectural Overview
===========================================================
```
```
┌──────────────────────────────────────────────────┐
│                ARCHI (jArchi Environment)        │
│                                                  │
│ ┌───────────────────────────────────────────────┐│
│ │      User: Select Element or View in Archi    ││
│ └────────────────────┬──────────────────────────┘│
│                      │                           │
│      ┌───────────────┴───────────────┐           │
│      │                               │           │
│      ▼                               ▼           │
│ ┌─────────────────┐         ┌──────────────────┐ │
│ │ Element DocMaker│         │ View DocMaker    │ │
│ │                 │         │                  │ │
│ │ Element DocMaker│         │ View DocMaker    │ │
│ │                 │         │                  │ │
│ │ (jArchi Scripts │         │ (jArchi Scripts) │ │
│ │  in Archi)      │         │ in Archi)        │ │
│ └────────┬────────┘         └────────┬─────────┘ │
│          │                           │           │
│          └───────────────┬───────────┘           │
│                          │                       │
│                          ▼                       │
│                 ┌─────────────────┐              │
│                 │ Ollama_Olalla   │              │
│                 │ .ajs            │              │
│                 │                 │              │
│                 │ Local AI        │              │
│                 │ Integration     │              │
│                 └────────┬────────┘              │
│                          │                       │
└──────────────────────────┼───────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────┐
│           AI_REST_JSON.js               │
│                                         │
│  REST API Communication Layer           │
│  JSON Payload Preparation & Parsing     │
│  Element Context Tracking & Persistence │
│  Retry Logic with Timeout Handling      │
│  File I/O for Documentation Storage     │
└────────────────────┬────────────────────┘
                     │
            (DocMaker scripts route here)
                     │
                     ▼
         Ollama Endpoint at localhost:11434
                     │
                     │ HTTP Request
                     │ (JSON Payload)
                     ▼
┌─────────────────────────────────────┐
│    OLLAMA (Local AI Runtime)        │
│                                     │
│  ┌────────────────────────────────┐ │
│  │  Local AI Model (e.g., Llama2, │ │
│  │  Mistral, Neural Chat, etc.)   │ │
│  │                                │ │
│  │  Generate Documentation:       │ │
│  │  - Element descriptions        │ │
│  │  - View analysis               │ │
│  │  - Architecture rationale      │ │
│  └────────────────────────────────┘ │
└────────────────────┬────────────────┘
                     │
                     │ HTTP Response
                     │ (AI-Generated Content)
                     ▼
┌─────────────────────────────────────────────┐
│  AI_REST_JSON.js (Response Handler)         │
│                                             │
│  Parse Response JSON                        │
│  Extract AI Output                          │
│  Save to documentation/{viewName}/json file │
│  Track element metadata & timestamp         │
└────────────────────┬────────────────────────┘
                     │
                     ▼
┌───────────────────────────────────────────────┐
│ ARCHI (jArchi Environment) - Post-Processing  │
│                                               │
│     ┌─────────────────────────────────────┐   │
│     │   Mark_it_Down.ajs                  │   │
│     │   Markdown Export & Formatting      │   │
│     │   - Format AI output as Markdown    │   │
│     │   - Structure documentation         │   │
│     │   - Add metadata/headers            │   │
│     └────────────────┬────────────────────┘   │
│                      │                        │
│                      ▼                        │
│     ┌─────────────────────────────────────┐   │
│     │   Java NIO.2 File System Operations │   │
│     │                                     │   │
│     │   - Directory Management            │   │
│     │   - File I/O Operations             │   │
│     │   - Robust Path Handling            │   │
│     └────────────────┬────────────────────┘   │
│                      │                        │
│                      ▼                        │
│     ┌─────────────────────────────────────┐   │
│     │   documentation/ (Output Folder)    │   │
│     │   │                                 │   │
│     │   ├── element_<name>.md             │   │
│     │   ├── view_<name>.md                │   │
│     │   └── [AI-Generated Markdown Files] │   │
│     └─────────────────────────────────────┘   │
│                                               │
└───────────────────────────────────────────────┘
```

At the model boundary, DocMaker translates jArchi proxy objects into bounded AI context rather than allowing the 
language model to mutate the architecture repository directly [27]. The element workflow serializes the selected 
element's name, ArchiMate type, specialization, existing documentation, model properties, and Markdown context of the 
containing view; the view workflow sends the view name, type, existing documentation, and purpose-oriented instructions 
[1]. This keeps inference anchored in explicit model data and makes omissions visible to an architect rather than 
silently fabricating repository state.

For element outputs, the “Create Assessment” branch does more than write narrative text: it creates an ArchiMate 
`assessment` element in the containing diagram [1] and associates it with the source concept through an association 
relationship. Replace and append operations instead update the source element's native documentation property. View 
output follows the same provenance principle by replacing the selected view's documentation and regenerating its 
dedicated JSON and Markdown artifacts, so the architecture model and exported document remain separate representations 
of the same result.

The two entry scripts operate as a small application layer inside Archi: they enumerate locally installed Ollama 
models through `ollama list`, present SWT-based confirmation and batch dialogs [28], process multiple selections 
serially, and expose replace, append, or assessment actions for elements. Serial processing is intentional; it limits 
concurrent inference load, preserves predictable model updates, and allows the element or view currently being 
documented to remain the unit of review [29, 30].

The AI transport is isolated in `AI_REST_JSON.js`. It issues a non-streaming `POST` request to the local Ollama 
`/api/generate` endpoint [29], explicitly encodes the UTF-8 JSON body and response, honors an optional model selected in 
the UI or the `AI_MODEL` environment variable, and separates timeout and HTTP failures from successful responses 
[30, 31]. A small retry policy executes up to three attempts only for timeout-like failures with a six-second delay; 
HTTP validation and unavailable-model errors remain explicit so that model configuration is diagnosable rather than 
hidden behind generated text.

Persistence is implemented with Java NIO.2 rather than ad hoc relative-file writes [32]. Each output is stored beneath 
`DocMaker/documentation/<sanitized-view-name>/` as `ai_documentation.json`, with entries keyed by the ArchiMate element 
ID and carrying element name, element type, ISO-8601 timestamp, content, view name, and version metadata. Replacement 
removes the previous entry for that element ID, append mode preserves prior entries, and the result is sorted 
chronologically and written through a FileChannel with create/truncate/write options and forced disk synchronization.

DocMaker therefore functions as an auditable drafting pipeline, not an autonomous architecture-authority mechanism. 
`Ollama_Olalla.ajs` exports the persisted JSON as Markdown, while `Mark_it_Down.ajs` can generate a view-oriented export 
grouped by ArchiMate layers and enriched with visible relationships and diagram notes [26]. Because generated narratives 
may contain reasonable architectural assumptions, unsupported inferences, or model-context gaps, they are intended for 
architect review and correction before becoming approved EA documentation or decision evidence [26].

_**Why Ollama?**_

Ollama was chosen as the local AI runtime instead of requiring a cloud-based AI service and an external API key. As a
Digital Business Practitioner, I wanted AI-infused documentation to provide greater control over potentially sensitive
Enterprise Architecture information and reduce dependency on external services.

Other considerations, including operational cost, performance, local execution, and the ability to work without an
Internet connection, also motivated the development of an offline documentation generator. The project builds upon the
broader concept of AI-infused ArchiMate documentation generation, while providing a distinct local-AI implementation
based on Ollama.

**Ollama model selection (interactive)**

- The DocMaker element and view scripts provide an interactive Ollama model selector.
- When you run a DocMaker script, the initial confirmation dialog will show an optional dropdown listing the locally-installed Ollama models (discovered by running `ollama list`).
- Choose an installed model to have the script use it for the AI request; the selected model is passed to the REST client (`AI_REST_JSON.js`) and included in the JSON request as `model: "<your-selected-model>"`.
- If no models are detected, or you cancel selection, the scripts fall back to the previous default model — preserving backward compatibility.

Usage notes & caveats
- Ollama must be installed and reachable from the Archi/JVM process PATH for model enumeration to work. If Archi is launched from a desktop shortcut, its environment PATH may differ from your PowerShell PATH — if models don't appear, try launching Archi from a terminal where `ollama list` works, or configure the full path to the `ollama` binary in a future update.
- The current implementation parses the textual output of `ollama list`. If your Ollama supports JSON output (for example `ollama list --json`), we can switch to JSON parsing for more robust model enumeration.
- Backwards compatibility: if no model is selected or none are found, the scripts continue to use the previous default model and behave the same as before.

This allows organizations to select an AI deployment approach appropriate to their technical and information-security
requirements.

## 4.5 Capability-Based Planning

<p align="center"><img src="images/Capability_Based_Planning.png" alt="Capability-Based Planning module" width="100%"></p>

> **Detailed documentation:** [Capability-Based Planning (CBP) Suite](Capability_Based_Planning/CBP_SUITE_DOCUMENTATION.md)

```
Capability_Based_Planning/
├── CBP_Move_1_Setup.ajs
├── CBP_Continue_Moves_2_to_7.ajs
├── CBP_SUITE_DOCUMENTATION.md
└── lib/
    ├── CBP_Capability_Discovery.js
    ├── CBP_Improvement_Tables.js
    ├── CBP_Strategic_Importance_Maturity_Diagrams.js
    ├── CBP_Assessment_Engine.js
    ├── CBP_Model_Inputs.js
    ├── CBP_Run_State.js
    ├── CBP_View_Generator.js
    └── CBP_Ollama_Worker.js
```

| Script or library | Description |
|---|---|
| `CBP_Move_1_Setup.ajs` | Creates the Capability Map and input worklists; optionally discovers provisional Capabilities with Ollama. |
| `CBP_Continue_Moves_2_to_7.ajs` | Validates inputs, calculates Moves 2–7, and generates the analytical CBP views. |
| `CBP_Capability_Discovery.js` | Builds bounded strategic context and validates grounded Ollama Capability proposals. |
| `CBP_Assessment_Engine.js` | Calculates maturity, strategic importance, landscape classifications, Goals, and actions. |
| `CBP_Model_Inputs.js` | Validates model properties and prepares maturity and strategic-importance inputs. |
| `CBP_View_Generator.js` | Generates Capability maps, worklists, and analytical assessment views. |
| `CBP_Improvement_Tables.js` | Renders CBP roadmaps, increment tables, and required-action tables. |
| `CBP_Strategic_Importance_Maturity_Diagrams.js` | Renders maturity, strategic-importance, and increment-roadmap diagrams. |
| `CBP_Run_State.js` | Provides model queries and persisted CBP workflow state. |
| `CBP_Ollama_Worker.js` | Discovers local Ollama models and handles bounded AI requests and errors. |

The Capability-Based Planning (CBP) module implements the seven moves described in "Capability-Based Planning, The Link
between Strategy and Enterprise Architecture" and "Capability-based Planning in 7 moves!" through
[`CBP_Move_1_Setup.ajs`](Capability_Based_Planning/CBP_Move_1_Setup.ajs) and
[`CBP_Continue_Moves_2_to_7.ajs`](Capability_Based_Planning/CBP_Continue_Moves_2_to_7.ajs).
Move 1 creates the Capability Map, input worklists, and durable model-local run record. For production planning, the
architect enters and validates evidence-based values in model Properties, saves, and runs the continuation. The planning
scripts do not infer maturity ratings, strategic impact, targets, actions, or priorities from element names or counts.
The seven-move planning method and capability-map practices inform the workflow's modeled stages and inputs [33-37].

<a id="cbp-data-entry-properties-and-values"></a>
#### 4.5.1 CBP Data-Entry Properties and Values

Enter these properties on the **underlying model elements' Properties tabs**, not on the generated view cards. Move 1
lists the inputs in its worklists. Replace `<YYYY>` with a year configured in the model's `CBP.Increments` property;
for example, use `.2000` only when `2000` is one of those configured years. Do not enter the angle-bracket
placeholders literally.

**Capability properties** — add these to each in-scope Capability:

| Property name | Value to enter |
|---|---|
| `CBP.Maturity.People` | Required integer from `0` to `4`. |
| `CBP.Maturity.Process` | Required integer from `0` to `4`. |
| `CBP.Maturity.Technology` | Required integer from `0` to `4`. |
| `CBP.Weight.People` | Optional finite number greater than `0`; defaults to `1` when absent. Sets People’s relative influence in the maturity calculation. |
| `CBP.Weight.Process` | Optional finite number greater than `0`; defaults to `1` when absent. Sets Process’s relative influence in the maturity calculation. |
| `CBP.Weight.Technology` | Optional finite number greater than `0`; defaults to `1` when absent. Sets Technology’s relative influence in the maturity calculation. |
| `CBP.InputCode` | Assigned by Move 1; a stable short code such as `CAP-001`. Use this code to identify the Capability in strategy impact property names. |

**Per-increment targets** — add these to each Capability for every configured year:

| Property name pattern | Example for 2000 | Value to enter |
|---|---|---|
| `CBP.TargetML.<YYYY>` | `CBP.TargetML.2000` | Required number from `0` to `4`; must be consistent with the dimension targets and their weights. |
| `CBP.Target.People.<YYYY>` | `CBP.Target.People.2000` | Required integer from `0` to `4`. |
| `CBP.Target.Process.<YYYY>` | `CBP.Target.Process.2000` | Required integer from `0` to `4`. |
| `CBP.Target.Technology.<YYYY>` | `CBP.Target.Technology.2000` | Required integer from `0` to `4`. |

**Actions and project priorities** — add these to a Capability only for a dimension whose target is above its current
maturity:

| Property name pattern | Example for People in 2000 | Value to enter |
|---|---|---|
| `CBP.Action.<Dimension>.<YYYY>` | `CBP.Action.People.2000` | Non-empty description of the improvement action. |
| `CBP.Project.<Dimension>.<YYYY>` | `CBP.Project.People.2000` | Non-empty project or package name. |
| `CBP.ProjectPriority.<Dimension>.<YYYY>` | `CBP.ProjectPriority.People.2000` | Positive integer; lower numbers rank first (for example, `1` ranks ahead of `2`). There is no configured maximum. |

Replace `<Dimension>` with `People`, `Process`, or `Technology`. For example, if the People target is higher than
current People maturity in 2000, enter the People action, project, and priority properties for that year.

Weights have no fixed upper limit: they are relative multipliers, not scores. For example, a weight of `2` gives a
dimension or strategy twice the influence of one weighted `1`, while `0.5` gives it half the influence. When comparing
weights within the same calculation, multiplying all of them by the same positive factor does not change the result.
Leave a weight absent to use the default `1`; zero and negative values are invalid.

**Strategy properties** — add these to each potential strategy element (Course of Action):

| Property name | Value to enter |
|---|---|
| `CBP.Role` | Set to the exact text `Strategy` only when the element is intended to be included as a strategy; otherwise leave unset. |
| `CBP.StrategyWeight` | Optional finite number greater than `0`; defaults to `1` when absent. Sets this strategy’s relative influence in the importance calculation. |
| `CBP.Impact.<CapabilityCode>` | Required integer `0`, `1`, or `2` for every in-scope Capability on each selected strategy: `0` = no contribution, `1` = some contribution, `2` = strong contribution. Example: `CBP.Impact.CAP-001`. |

The short Capability code in `CBP.Impact.CAP-001` identifies **which Capability is being rated**; the value records
that Capability's contribution to the strategy. Impact ratings must be whole numbers—`1.3` is invalid.

**Model-level properties:**

| Property name | Value to enter |
|---|---|
| `CBP.Increments` | Required consecutive four-digit years separated by commas, such as `2000,2001`. Move 1 prompts for this if it is absent. |
| `CBP.AcceptanceTolerance` | Optional number from `0` to `4`; defaults to `0`. |

The seven moves are implemented as follows:

The **Capability Map** contains in-scope Capability elements and their explicitly modeled Composition or
Aggregation relationships to other in-scope Capabilities. When the user opts in, Move 1 can add provisional
Capability candidates proposed from bounded strategic model labels. Value Streams, Resources, and Courses of Action
remain evidence sources rather than map nodes. Courses of Action are separate potential strategy inputs and are the
only elements eligible for `CBP.Role=Strategy`. If no Capability hierarchy is modeled, Move 1 shows the Capabilities
without inventing relationships and warns that decomposition must be modeled.

The supplied “Capability-based Planning in 7 moves!” article recommends analytically extracting capabilities from
strategic documents and analyzing value streams for capabilities needed by each stage, followed by combining
approaches and validation with business owners. Optional Move 1 discovery supports this analysis by sending one
compact Ollama request with bounded names/types of Value Streams, their directly composed stage names, selected
strategy/resource/goal/outcome/driver labels, and existing Capability names. Ollama can propose up to three
provisional Capabilities with grounded source-label or BMC-content evidence. The request also includes bounded text
from native `canvas-model` or `archimate-diagram-model` views. A view qualifies when at least six of the nine
standard Business Model Canvas block headings are recognized among its Canvas blocks or ArchiMate elements, or its
name identifies it as a Business Model Canvas. Folder names do not affect selection. Included text can contain Canvas block/sticky labels and text, ArchiMate element labels/documentation, and diagram-note text inside qualifying views. At most three qualifying content-bearing views,
12 items per view, 24 items total, 180 characters per item, and 2,400 BMC text characters total are included.
View and item names are limited to 60 characters. These labels and excerpts are limited evidence, so architects must
review proposals and determine coverage, granularity, hierarchy, and strategic relevance [34-37].

1. **Identify and model capabilities:** show a structured, Capability-only map from existing Capability concepts,
their modeled hierarchy, and any provisional discovery candidates for architect review, plus separate input worklists.
2. **Assess maturity:** calculate a weighted overall score from People, Process, and Technology ratings, and present the
result in a maturity heatmap.
3. **Assess strategic importance:** calculate weighted impact from strategy elements explicitly marked
`CBP.Role=Strategy`, then present the normalized score in a strategic-importance heatmap.
4. **Analyze the landscape:** plot capabilities with complete assessments in the Maturity-Level/Strategic-Importance
(ML-SI) matrix and classify their position using the configured acceptance tolerance.
5. **Set improvement goals:** validate overall and dimension-level targets across configured increments and create Goals
for valid target states.
6. **Define actions:** create traceable Work Packages for explicitly described dimension improvements.
7. **Design the change portfolio:** group actions into projects by increment and project name, then order projects by
declared priority.

<p align="center"><img src="images/Capability_Based_Planning_2.png" alt="Capability-Based Planning maturity and target roadmap" width="100%"></p>

The article's moves are an architecture-and-planning method. The script operationalizes the parts that can be represented
as explicit model inputs and repeatable checks. It cannot replace the human analysis that creates and governs those
inputs [33-35].

| Move | EA purpose in the paper | What the script does | What remains a human responsibility                                                                                                                                                                                                        |
|---|---|---|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **1. Identify and model business capabilities** | Build and refine a capability map from strategy, value streams, organization, and reference models; profile the capabilities and check coverage and granularity. | Displays existing Capability elements, modeled Capability Composition/Aggregation hierarchy, and optionally up to three provisional Ollama proposals grounded in bounded strategic labels, Value Stream stages, and Canvas content. Profiles and Course of Action strategy inputs are separate. No hierarchy is inferred. | Reviewing candidate capabilities and analyzing strategic documents, value streams, organizational structure, and reference models; validating names, scope, coverage, granularity, hierarchy, and strategy relevance with business owners. |
| **2. Assess maturity** | Assess each Capability's People, Process, and Technology maturity and calculate an overall maturity using a weighted mean; display a maturity heatmap. | Reads three 0–4 ratings, applies optional positive weights, calculates the weighted mean, writes `CBP.Result.Maturity`, and displays the nearest integer band. | Assigning defensible ratings using the article's dimension rubrics and choosing weights. Ratings are not inferred from process counts, applications, or model structure.                                                                   |
| **3. Assess strategic importance** | Evaluate how each Capability contributes to the enterprise's strategies; consolidate and normalize impacts; display strategic importance. | Reads impact scores on explicitly tagged strategy concepts, applies optional strategy weights, normalizes the weighted average to 0–4, writes `CBP.Result.StrategicImportance`, and creates a heatmap. | Selecting relevant strategies, deciding their weights, and judging every Capability/strategy impact pair. The code's score is only as sound as those inputs.                                                                               |
| **4. Analyze the capability landscape** | Combine maturity and importance in an ML-SI matrix; interpret gaps, comfort, and an acceptance band. | Plots fully assessed concepts in rounded matrix cells, classifies using exact score difference and tolerance, and records `CBP.Result.Zone` and `CBP.Result.Gap`. | Interpreting strategic risk, deciding what constitutes acceptable capability risk, and validating that the threshold suits the enterprise.                                                                                                 |
| **5. Set improvement goals** | Define target maturity and staged increments, informed by strategy, resources, timelines, and management judgment. | Validates supplied overall and dimension targets, progression, weighted consistency, and the final target relative to strategic importance; creates a Goal per valid increment. | Choosing targets, timelines, resource feasibility, and which capabilities should be improved. The article explicitly treats goal setting as contextual, not a rigid algorithm.                                                             |
| **6. Define actions** | Translate each planned dimension-level maturity transition into concrete People, Process, and Technology actions. | For every dimension whose target rises, requires an action description, project name, and priority. Validated records become traceable Work Package concepts and links. | Defining actions that are sufficient, feasible, sequenced, owned, resourced, and appropriate to the actual capability. Text is supplied by the architect; the script does not invent it.                                                   |
| **7. Design the change portfolio** | Consolidate actions into coordinated projects/programs using capability-based, dimension-based, or hybrid grouping and organizational context. | Groups actions by increment and entered project name, requires a consistent priority within a project/year, sorts lower priorities first, creates project Work Packages, and displays containment links. | Selecting a grouping strategy, resolving dependencies, capacity and budget trade-offs, including build-versus-buy choices [38], preparing charters, and governing implementation. |

Move 1 optionally uses local Ollama to propose provisional Capabilities from a single compact request containing
bounded strategic element names/types, directly composed Value Stream stage names, and capped content from
identified Business Model Canvas views. Proposals must cite supplied source references and quote an
exact source/stage name or BMC excerpt; the script validates that evidence and rejects duplicates before creating
any candidates. Review, edit, or remove each proposal before continuing. Ollama does not provide maturity ratings,
strategic impacts, weights, targets, actions, or priorities; those remain user-entered.

Move 1 creates the Capability-only Map, Capability Profiles and Inputs, and Strategy Inputs views; it does not create
analytical assessment views. The continuation creates the maturity and strategic-importance heatmaps, ML-SI matrix,
three-form Strategic Importance and Maturity Diagrams, Improvement Roadmap Tables, valid Goals, actions and change
portfolio, and overview. Managed views use ownership markers and stop on ambiguous name collisions rather than
overwriting user-owned views. Only Courses of Action marked exactly `CBP.Role=Strategy` are included; without any
selected Courses of Action, strategic importance remains unresolved rather than being treated as zero.


_Local Ollama discovery_

Ollama is optional and is called only when the user enables Capability discovery in Move 1 and selects an installed
model. The single request contains bounded strategic element names/types, directly composed Value Stream stage names,
existing Capability names, and text from `canvas-model` or `archimate-diagram-model` views whose Canvas block or
ArchiMate element headings match at least six standard BMC categories, or the view name identifies it as a Business
Model Canvas. Folder names do not affect selection. Included text is limited to Canvas block/sticky labels and text, 
ArchiMate element labels/documentation, and diagram-note text inside qualifying views. Content is capped at three 
qualifying views, 12 items per view, 24 items total, 180 characters per item, and 2,400 BMC text characters total. The 
worker communicates with the local endpoint at`http://localhost:11434`; discovery is limited to one request and up to 
three provisional candidates. All candidates require architect review.


<a id="bizmodelcanvas"></a>
### 4.6 **BizModelCanvas**

<p align="center"><img src="images/BizModelCanvas.png" alt="BizModelCanvas module" width="100%"></p>

> **Detailed documentation:** [BizModelCanvas Module](BizModelCanvas/BIZMODELCANVAS_DOCUMENTATION.md)

```
BizModelCanvas/
├── BizModelCanvas-GUI-EN.ajs
├── BIZMODELCANVAS_DOCUMENTATION.md
├── gui/
│   └── BizModelCanvasUI.js
├── img/
│   └── labelPic_EN.png
├── lib/
│   ├── bmcDetector.ajs
│   └── bmcGenerator.ajs
└── scripts/
    ├── Analyze Model for Value Proposition.ajs
    ├── Cleanup Value Propositions.ajs
    ├── convertBMCtoArchiMate.ajs
    ├── Create Enhanced Value View.ajs
    ├── Debug View and Model.ajs
    ├── Deep Model Intelligence.ajs
    ├── Detect Duplicate Value Propositions.ajs
    ├── Diagnose Value Proposition Structure.ajs
    ├── Draw BMC Graphic.ajs
    ├── Generate BMC from Model.ajs
    └── Test Relationship Types.ajs
```

| Script | Description |
|---|---|
| `BizModelCanvas-GUI-EN.ajs` | Provides the graphical launcher for the BizModelCanvas analysis, view-creation, testing, and generation tools. |
| `Analyze Model for Value Proposition.ajs` | Analyzes the model and its relationships for value-proposition evidence. |
| `Cleanup Value Propositions.ajs` | Removes or cleans duplicated or structurally weak value-proposition content. |
| `convertBMCtoArchiMate.ajs` | Extracts the nine BMC building blocks and creates a corresponding ArchiMate view. |
| `Create Enhanced Value View.ajs` | Creates an enhanced value-proposition view using ArchiMate notation. |
| `Debug View and Model.ajs` | Displays diagnostic information for the BMC view and underlying model. |
| `Deep Model Intelligence.ajs` | Performs deeper model-level analysis and business-model metrics. |
| `Detect Duplicate Value Propositions.ajs` | Finds duplicate or highly similar value-proposition concepts. |
| `Diagnose Value Proposition Structure.ajs` | Checks the structure and completeness of value-proposition definitions. |
| `Draw BMC Graphic.ajs` | Draws a high-resolution Business Model Canvas graphic outside the ArchiMate model. |
| `Generate BMC from Model.ajs` | Generates or updates Business Model Canvas elements from existing model content. |
| `Test Relationship Types.ajs` | Tests supported relationship types and their behavior in the BMC workflow. |
| `bmcDetector.ajs` | Detects and extracts the existing BMC structure from the ArchiMate model. |
| `bmcGenerator.ajs` | Generates the converted ArchiMate representation and related view content. |

<a id="business-model-canvas-generation--analysis"></a>
#### 4.6.1 A Business Model Canvas Generation & Analysis

As a module of BizDiag software package, BizModelCanvas collection is a toolkit for analyzing value propositions, 
producing enhanced views, and converting Business Model Canvas layouts into ArchiMate views. It is built to run inside 
Archi using the jArchi (GraalJS) environment and includes a GUI launcher (BizModelCanvas-GUI-EN.ajs) for accessing and
executing a set of helper/analysis scripts in the
scripts/ folder. The scripts in this script-suite are the result of deeply researching the field of digital business 
model, and applying the findings of the conducted research on these scripts. These scripts perform a wide range of 
operations on the BMC, namely, they analyze models for all the nine building blocks of their business model canvas
[21, 23].

BizDiag provides a unified GUI system for managing BizModelCanvas jArchi scripts and accessing enterprise
architecture analysis tools.

For using the GUI, launch either BizModelCanvas GUI script from Archi’s Scripts Manager. The GUI attempts to locate the 
suite automatically.

The BizModelCanvas-GUI-EN script provides access to the functionality of the nine Business
Model Canvas through a three-tabbed dialog box.

1. The first tab, 'Analysis', lets the user analyze the model for value propositions, clean up value propositions,  
detect duplicate value propositions, and diagnose the value proposition structure.

2. The second tab, 'Creating Views', allows the user to create a view with enhanced value proposition and also convert  
the BMC to ArchiMate notation. This tab has two buttons, `scripts/Create Enhanced Value View`, and 
`scripts/convertBMCtoArchiMate`. The former script/button creates an enhanced 'Value Proposition View', in Models Panel 
in Archi, completely in the ArchiMate notation, while the second script/button performs elements discovery, relationship 
analysis, value proposition view creation, and populating the new created view with the new enhanced ArchiMate-notation 
value proposition view. This script, 'convertBMCtoArchiMate.ajs',is the meat of this script-suite. It finds BMC canvas 
within the current ArchiMate model; extracts its nine building blocks; Finds the BMC cells' connections in the extant 
BMC canvas, converts them to semantic ArchiMate notation, and finally, creates a new view in ArchiMate notation, 
utilizing Business Model Canvas Detector (`lib/bmcDetector.ajs`), and Business Model Canvas Generator 
(`lib/bmcGenerator.ajs`) scripts.

3. The third tab, 'Testing', provides tools for debugging the view and model, providing deep model intelligence, as well
as testing relationship types. When available, the Business Model Canvas (BMC) is commonly located within the  
Architecture Vision (TOGAF Phase A) section of an EA repository, although many models may not contain a BMC artifact [39].
BMC can be used as an input for analytical and transformation workflows, for the BizModelCanvas script-suite.

4. The fourth tab, called BMC Generation, does only one thing through the scripts/Draw BMC Graphic.ajs, which is to draw
a high resolution BMC graphic in a new shell, while saving a copy in PNG format, in the %TEMP% directory of your 
operating system, based on the existing BMC elements in the model. Unlike the second tab (Creating View), which creates 
view within the ArchiMate model, this script/button does not create a new view in the model. I refrained from creating a 
view and embedding the BMC in it, for two reasons. First, some ArchiMate models already include a BMC view, and this new 
view could be deemed as duplication. The stakeholders expect to have one unique BMC as the source of truth. 
Second, the script-generated BMC needs human supervision and modification, in any case, as BMC is a delicate high-level 
business artifact whose importance could be far beyond than anything else in the organization, and hence an 
auto-generated once could not be trusted without human supervision. Therefore, as the author of this script, I strongly 
believe that the auto-generated BMC should only be used as a draft, or a hint, for drawing the final BMC.

Save for the 'Draw BMC Graphic.ajs', which draws Business Model Canvas Graphic, the other ten scripts are each
accessible either directly, or through the four tabs of 'BizModelCanvas-GUI-EN.ajs'.

Apart from the deep analysis, finding BMC errors, debugging and cleaning up the model, checking for the existence of any
critical definition gaps, and providing the business analysts with the precious business model metrics, this BMC 
script-suite is equipped with two operational scripts, videlicet, 'Create Enhanced Value View.ajs', and 
'convertBMCtoArchiMate.ajs'.

This helps connect business model thinking with Enterprise Architecture modeling, enabling stakeholders to read and 
process the BMC in the ArchiMate view, and hence relating to the model as a whole. Besides, mapping BMC to ArchiMate 
architectural view representation can help organizations to analyze the business model in the context of the overall 
architecture, and hence to identify potential gaps, misalignments, or opportunities for improvement. Moreover, a wide 
variety of new views, e.g., 'Core Capability View', 'Customer Interaction View', and 'Value Proposition View', in 
ArchiMate notation, will be derived from the BMC input [21-22].

There are three omnipresent traits, constructing business model foundation, on almost each and every definition of
business model:

| Trait                 | Description                                                                           |
|-----------------------|---------------------------------------------------------------------------------------|
| **Value Proposition** | What value the business promises to deliver to its customers.                         |
| **Value Creation**    | How the business creates and delivers that value.                                     |
| **Value Proposition** | How the business converts the delivered value into revenue or other economic returns. |

<p><small>Therefore, I decided to factor in the aforementioned attributes to BizModelCanvas scripts, and these concepts should be
reflected in the future developments of BizModelCanvas script-suite [21-23]. Occasionally, you also have to tend your
ArchiMate model and its evolutions over time, and be mindful of the very fact that business model is not a static entity,
and it changes throughout your organization lifetime. As a result, you have to mend your business model canvas,
periodically, and run this script suite against your model to see if the model changes lead to a different BMC. After
all, if you take care of your business model, your business model will take care of you!</small></p>

---

## 5. Why ArchiMate & jArchi?

BizDiag is built around the ArchiMate modeling language and the Archi modeling tool, with jArchi providing scripting 
capabilities [1, 25, 27]. This combination provides a practical foundation for architecture automation:

- ArchiMate provides a structured architecture language.
- Archi provides a practical modeling environment.
- jArchi exposes the architecture model programmatically.
- Java and JavaScript provide application and automation capabilities.
- Databases provide structured data analysis.
- AI can provide additional analysis and documentation capabilities.

The result is an architecture environment where models can become more than static documentation.

---

## 6. Technology Stack

| Technology   | Role                                                                                                                       |
|--------------|----------------------------------------------------------------------------------------------------------------------------|
| Archi        | Enterprise Architecture modeling environment                                                                               |
| ArchiMate    | Enterprise Architecture modeling language                                                                                  |
| jArchi       | Architecture model scripting plugin for Archi                                                                              |
| Java         | Standalone application development                                                                                         |
| JavaScript   | Both as outer structure of jArchi scripts and as standard .js JavaScript code, used in helper files.                       |
| GraalJS      | JavaScript language implementation, providing Java interop, in 2 flavors: jArchi scripts & standalone GraalJS applications |
| JDBC         | Java Database Connectivity                                                                                                 |
| H2           | Lightweight database and in-memory analysis                                                                                |
| JSON / JSONL | Structured architecture data                                                                                               |
| XML          | Utilized in pom.xml for Apache Maven projects' build and configuration information                                         |
| CSV / Excel  | Data export and storage for later analysis                                                                                 |
| AI Models    | AI-infused analysis and documentation                                                                                     |
| Ollama       | Local AI model management and execution                                                                                    |


---

## 7. Data Flow

A typical BizDiag workflow can be represented as:

```
                 +----------------------+
                 |   ArchiMate Model    |
                 +----------+-----------+
                            │
                            ▼
                 +----------------------+
                 |    BizDiag Engine    |
                 +----------+-----------+
                            │
              +-------------+-------------+
              │                           │
              ▼                           ▼
     +------------------+      +----------------------+
     | Architecture     |      | AI Analysis          |
     | Analysis         |      |                      |
     +------------------+      +----------------------+
              │
              ▼
     +----------------------+
     | Transformation &      |
     | Export                |
     +----------+-----------+
                │
                ▼
     +----------------------+
     | Architecture         |
     | Intelligence         |
     +----------+-----------+
                │
                ▼
     +----------------------+
     | Strategic /          |
     | Operational          |
     | Decision Support     |
     +----------------------+
```

---

## 8. Modular Architecture

BizDiag is not intended to be a single monolithic application.

The project consists of multiple components, including:

- Business–IT Alignment Analysis
- ClientServer_DB (DB_Log, GraalJS client/server, REST logger, NIO logger, and Java DB logger)
- Generate Documentation
- GraalJS TimeServer
- Business Model Canvas

Individual components can be used independently.

Organizations can also combine or extend components to create architecture workflows tailored to their own environment.

---

## 9. Extensibility

BizDiag is designed to be extended.

Potential extension areas include:

- New architecture analyses
- Custom business rules
- New data-export formats
- Additional AI providers
- Custom SQL analysis
- Organization-specific architecture metrics
- Custom reporting
- Integration with external systems
- Custom transformation pipelines
- Client/server architectures
- Bespoke Enterprise Architecture automation

The source code is available so that architects, developers, researchers, and organizations can inspect, adapt, and 
extend the implementation according to the terms of the license.

---

## 10. Deployment Capabilities

BizDiag components can be used in different deployment scenarios, including:

- Local desktop workflows
- Architecture-team environments
- Client-side tools
- Server-side applications
- Database-backed environments
- Hybrid architecture automation workflows

Deployment architecture depends on the specific BizDiag component and its intended use.

---

## 11. Intended Users

BizDiag is intended for people and organizations working with Enterprise Architecture and related disciplines, including:

- Date Engineers
- Strategy Firms
- Digital Strategists
- Business Architects
- IT Solution Providers
- Enterprise Architects
- Business Model Analysts
- Digital Business Analysts
- Architecture Governance Teams
- Enterprise Architecture Consultants
- Digital Transformation Practitioners
- Enterprise Architecture Researchers and Academics
- Research & Development Departments of IT Solution Firms
- Software Developers Interested in Software Architecture Models & Polyglot Programming
- 'Information Technology', 'Computer Science', and 'Software Engineering' Professors & Students

---

## 12. Example Use Cases

BizDiag can support use cases such as:

- Business–IT Alignment
- Architecture Reporting
- AI-Infused Documentation
- Architecture Data Analysis
- Digital Strategy Formulation
- Custom Architecture Automation
- Enterprise Architecture Assessment
- Business Model to Architecture & vice versa

---

### 12.1 Enterprise Architecture Assessment
An existing ArchiMate model can be examined through BizDiag's analysis modules to identify structural conditions that
warrant further architectural investigation. This assessment approach is informed by Design Science Research (DSR):
the relevance cycle connects the analysis with practical Enterprise Architecture concerns, the design cycle guides the
development and application of research-informed analysis artifacts and rules, and the rigor cycle grounds findings in
established academic and domain knowledge [3-4]. Evaluation can then examine whether the implemented rules and generated
views provide useful, credible, and repeatable insights when applied to a model. BizDiag does not treat detected
conditions as definitive judgments; its structured findings serve as evidence for architect and stakeholder evaluation.

---

### 12.2 Business–IT Alignment
Business and IT architecture relationships can be reviewed together to reveal potentially unsupported capabilities,
services, applications, or technology dependencies. BizDiag provides a structured, literature-informed assessment
context in which weak, missing, or conflicting relationships are classified as indicators for further investigation
rather than as automatic statements that a misalignment exists.

---

### 12.3 Architecture Data Analysis
Architecture model information can be extracted into structured formats and analyzed as data. This enables teams to
query element, relationship, property, and view information, combine it with other analytical inputs, and create
organization-specific SQL or spreadsheet-based investigations without treating the model solely as a visual artifact.

---

### 12.4 AI-Generated Documentation
Architecture descriptions and documentation can be enriched through locally hosted LLMs, which help interpret
selected elements or views and produce draft narratives for review. BizDiag's AI-infused workflows keep model extraction
and AI interaction separate, support local Ollama deployments, and preserve the role of the enterprise architect as the 
reviewer and final editor of generated content.

---

### 12.5 Business Model to Architecture
A Business Model Canvas can be analyzed and connected with a corresponding ArchiMate model. BizDiag can help identify
value propositions and related concepts, transform relevant BMC information into ArchiMate-oriented views, and support
stakeholder review of the relationship between business model structures and enterprise architecture.

---

### 12.6 Architecture Reporting
Architecture information can be exported in formats such as JSONL, CSV, and Excel for reporting and downstream
processing. These outputs support architecture reviews, dashboards, data exchange, academic analysis, and integration
with business tools, while retaining model-derived identifiers and relevant structure where applicable.

---

### 12.7 Custom Architecture Automation
Organization-specific scripts and applications can be built around an existing ArchiMate repository. Architects and
developers can reuse BizDiag's modular patterns to implement local policies, recurring assessments, tailored reports,
integrations, and transformation workflows that address their operational context.

---

## 13. Installation & Running

### 13.1 Installation

BizDiag consists of multiple components, and installation depends on the specific component being used.

Typical requirements may include:

- Archi (5.10 or later)
- jArchi plugin (1.11 or later)
- An ArchiMate or compatible XML EA model
- GraalVM (25 or later) for standalone Java applications
- Apache Maven for building standalone Java and GraalJS applications
- Ollama and any Optional locally-installed AI model

Detailed installation instructions for individual components are provided in their respective documentation. For 
command-line tools, a `running.txt` file is included in the repository to provide the commands for running the 
applications. Alternatively, `BizDiag-GUI.ajs` is the all-in-one graphical user interface entry point to BizDiag.
Its five runnable-module tabs provide access to their scripts, while one `ClientServer_DB` tab contains a visually
distinct nested tab for each of the five client/server modules and its setup and command-line instructions. Users can
access the GUI-based applications and client/server guidance without browsing through BizDiag's directories and 
subdirectories.

### 13.2 Running

#### 13.2.1 Central module launcher

For **BizDiag**, run `BizDiag-GUI.ajs` from Archi's jArchi Scripts Manager to open the six-tab BizDiag launcher. Five 
tabs launch existing BizDiag entry scripts; the `ClientServer_DB` tab contains a distinct nested tab for each of its 
five submodules. Open an ArchiMate model before running module actions. External servers and command-line applications
must still be started separately as described in the relevant sub-tab.

For **BizDiag-Premium**, run `BizDiag-Premium-GUI.ajs` from Archi's jArchi Scripts Manager to open the seven-tab 
BizDiag-Premium launcher. Five tabs launch existing BizDiag entry scripts; the `ClientServer_DB` tab contains a distinct
nested tab for each of its five submodules. You can Open an ArchiMate model before running module actions. External 
servers and command-line applications must still be started separately as described in the relevant sub-tab. The seventh 
tab contains nested Reference Enterprise Models. You can access each of the reference enterprise models, directly from 
its corresponding tab, nested within Reference Enterprise Models tab. You can read the documentation of each reference 
enterprise model right in the GUI.

**An Integrated, Ready-to-Use Environment:** BizDiag-Premium can also be delivered as an all-in-one, pre-packaged
distribution built upon Archi. Taking advantage of Archi's extensible and customizable packaging capabilities, this
distribution brings together Archi, jArchi, coArchi2, a customized splash screen, selected third-party and custom
plugins, the BizDiag automation suite, and proprietary BizDiag Industry Intelligence modules in a unified, ready-to-use
environment. This approach simplifies deployment and setup, reduces the need for users to install and configure
individual components, and provides a consistent working environment tailored to the organization's enterprise
architecture and digital strategy needs.

> **NOTE** For an all-in-one pre-packaged version of __`{Archi + jArchi + coArchi2 + custom splash screen + other custom plugins + BizDiag + custom BizDiag Industry Intelligence modules}`__,
> please [email me](mailto:ebrahimpak@mailfence.com), or contact me on **WhatsApp:** [@BizDiag](https://wa.me/447385990306) and I will provide you with the terms and conditions for obtaining the downloadable custom package.

---

## 14. Model Input

BizDiag architecture-analysis workflows operate on ArchiMate models created or maintained in Archi.

---

## 15. Repository Structure

The repository is organized into module folders at the repository root. Build outputs and IDE metadata are omitted from
this overview.

```
BizDiag/
├── README.md
├── LICENSE
├── LICENSE-FR
├── CITATION.cff
├── BizDiag-GUI.ajs
├── Capability_Based_Planning/
│   ├── CBP_Move_1_Setup.ajs
│   ├── CBP_Continue_Moves_2_to_7.ajs
│   └── lib/
│       ├── CBP_Capability_Discovery.js
│       ├── CBP_Improvement_Tables.js
│       ├── CBP_Strategic_Importance_Maturity_Diagrams.js
│       ├── CBP_Assessment_Engine.js
│       ├── CBP_Model_Inputs.js
│       ├── CBP_Run_State.js
│       ├── CBP_View_Generator.js
│       └── CBP_Ollama_Worker.js
├── Business_IT_Alignment/
│   ├── BusinessITAlignment_EN.ajs
│   ├── BUSINESS-IT_ALIGNMENT_DOCUMENTATION.md
│   └── img/
│       ├── labelPic.png
│       └── sellIcon.png
├── DocMaker/
│   ├── AI_Element_DocMaker_EN.ajs
│   ├── AI_View_DocMaker_EN.ajs
│   ├── AI_REST_JSON.js
│   ├── Ollama_Olalla.ajs
│   ├── Mark_it_Down.ajs
│   └── DOCMAKER_DOCUMENTATION.md
├── UML/
│   ├── Application_View_to_UML.ajs
│   ├── sendToAI.js
│   └── UML_MODULE_DOCUMENTATION.md
├── BizModelCanvas/
│   ├── BizModelCanvas-GUI-EN.ajs
│   ├── BIZMODELCANVAS_DOCUMENTATION.md
│   ├── gui/
│   ├── img/
│   ├── lib/
│   └── scripts/
├── ClientServer_DB/
│   ├── DB_Log/
│   ├── GraalJS_ClientServer_Template/
│   ├── GraalJS_Element_RESTLogger/
│   ├── GraalJS_NIOLoggerServer/
│   └── Java_DBLoggerServer/
└── logo/
```

Each module folder contains its own scripts, resources, or server-side source files.

---

## 16. Open Source & Commercial Services

BizDiag is released under the CeCILL-B Free Software License, a French-law software license developed by CEA, CNRS,
and Inria.

The BizDiag source code is made available for inspection, use, modification, integration, and redistribution in 
accordance with the terms and conditions of the CeCILL-B license.

CeCILL-B grants broad freedom to reuse and redistribute the software, including within proprietary or commercial 
software, while imposing a strong obligation to preserve and acknowledge the authorship and licensing of the original 
software when it is incorporated into another work.

The open-source distribution of BizDiag is intended to provide:

- Transparency of the software and its implementation
- Freedom to inspect, use, modify, and redistribute the software
- Technical independence
- Reproducibility
- Extensibility and integration
- Community collaboration
- Reduced vendor lock-in

Professional services may be provided separately, including:

- Enterprise Architecture assessment
- Enterprise Architecture implementation
- Architecture automation
- BizDiag implementation
- Client/server deployment
- Integration with existing systems
- Organization-specific customization
- Bespoke and ad-hoc development
- Custom architecture analysis
- Training
- Technical consulting
- Enterprise Architecture consulting

Such services may be provided under separate commercial agreements defining their respective scope, deliverables, 
responsibilities, fees, support arrangements, intellectual-property provisions, and other applicable terms.

The open-source software and professional services are therefore complementary but legally distinct: BizDiag provides an
open and reusable technical foundation, while professional services may address organization-specific architecture, 
implementation, integration, development, training, and consulting requirements.

Nothing in the CeCILL-B license obliges the copyright holder or any contributor to provide technical assistance, 
maintenance, customization, implementation services, or other professional services for BizDiag.

---

## 17. Design Principles

BizDiag's design principles describe how the suite turns architecture models
into useful analysis while keeping the model, tools, and human decisions
connected. They are reflected across its jArchi diagnostics, pragmatic approach
towards the digital strategy concepts, structured-data and database integrations, 
Business Model Canvas tools, local-AI workflows, AI incorporation into EA applications, 
and capability-based planning. The principles guide implementation; they do
not imply that every module has identical features or deployment requirements.

### 17.1 Model as Data

BizDiag treats an ArchiMate model as structured information that can be queried
and transformed, not only as a visual diagram. Its tools inspect model elements,
properties, and relationships; other modules extract that information to
formats such as JSON/JSONL, CSV, or database records for SQL analysis and
reporting. Generated findings and planning outputs can also be connected back
to the model concepts they describe.

### 17.2 Automation First

Repeatable tasks—such as checking model relationships and metadata, validating
planning inputs, calculating weighted assessments, generating views, and
exporting architecture data—are candidates for automation. Automating these
steps makes the process more consistent and easier to repeat, while leaving
interpretation, input quality, and remediation to the people responsible for
the architecture.

### 17.3 Open Architecture

The suite builds on ArchiMate and Archi, with jArchi, Java, GraalJS, and 
JavaScript supporting model automation and integration. Its components use
established formats and interfaces—including JSON/JSONL, CSV, SQL databases,
REST, and TCP—where appropriate, so architecture information can participate 
in different analysis and reporting workflows. The source is available for
inspection and adaptation under the repository's license.

### 17.4 Practical Intelligence

Analysis is intended to produce actionable evidence, not an opaque declaration
that an architecture is “good” or “bad.” For example, Business–IT Alignment
reports identify model conditions for review, while Capability-Based Planning
calculates results from explicit ratings, impacts, targets, and actions and
shows them in generated views. Findings and calculated outputs remain bounded
by their model evidence and input quality.

### 17.5 Human-in-the-Loop

Architects and stakeholders remain responsible for evaluating evidence,
choosing strategy and ratings, validating goals and actions, and deciding what
to change. Automated checks expose conditions in the model for investigation;
they do not establish that the same conditions exist in organizational
practice. Optional local Ollama discovery can propose provisional Capability
candidates with source evidence, but those candidates require architect
review and do not supply maturity or strategic-impact assessments.

### 17.6 Modular Design

BizDiag is organized as distinct tools rather than one mandatory,
all-or-nothing workflow. Business–IT Alignment, ClientServer_DB,
BizModelCanvas, and the root-level UML, DocMaker, and Capability-Based Planning
modules can serve different needs;
inside Capability-Based Planning, setup and assessment continuation are
separate stages supported by focused helper modules. This separation lets
teams use relevant capabilities independently and combine them where a broader
workflow is useful.

### 17.7 Technology Independence

Technology independence means that the implementation is inspectable and
adaptable, and that architecture data can be exchanged with familiar tools and
formats instead of being trapped in a closed service. The suite uses local
execution options—including optional local Ollama for selected workflows—and
multiple integration approaches, but it still depends on technologies such as
Archi and jArchi for its model-based scripts. The principle is therefore
practical flexibility and reduced lock-in, not a claim that BizDiag is
platform-independent.

---

## 18. Current Scope

BizDiag currently focuses on:

- Enterprise Architecture automation
- ArchiMate model analysis
- jArchi automation
- Business–IT alignment analysis
- Architecture data extraction
- SQL-based architecture analysis
- AI-infused architecture documentation
- Business model analysis
- Business Model Canvas transformation
- Architecture data export
- Digital strategy support

The project is actively evolving, and capabilities may change as additional tools and applications are added.

---

## 19. Roadmap

Potential future development areas include:

- Additional architecture analysis algorithms
- Advanced Business–IT alignment analysis
- Additional AI integrations
- Improved local AI support
- Architecture knowledge graphs
- Advanced architecture metrics
- Automated architecture reporting
- Additional business model transformations
- Additional database integrations
- Web-based architecture analysis
- Client/server architecture services
- Expanded API capabilities
- Additional visualization and dashboard capabilities
- Integration with other Enterprise Architecture tools

The roadmap is subject to change based on technical development and practical requirements.

---

## 20. Contributing

Contributions, suggestions, issue reports, and technical discussions are welcome.

BizDiag welcomes contributions in areas including jArchi scripting, Java applications, architecture analysis, 
business–IT alignment, documentation, integrations, AI capabilities, testing, and performance improvements.

Before undertaking substantial changes, please open an issue to discuss the proposed approach.

For contribution guidelines, development conventions, and submission procedures, see [CONTRIBUTING.md](.github/CONTRIBUTING.md).

BizDiag is released under the **CeCILL-B Free Software License**. Contributors and users should observe the applicable 
licensing, copyright, and attribution requirements described in the [LICENSE](LICENSE) file.

For information on citing BizDiag in academic and professional work, see [Citing BizDiag](#21-citing-bizdiag).

---

## 21. Citing BizDiag

BizDiag is released under the **CeCILL-B Free Software License**. If you incorporate BizDiag or portions of its source
code into another software product or work, the applicable copyright, licensing, and attribution notices must be
preserved in accordance with the terms of the CeCILL-B license.

For research, academic work, technical documentation, presentations, publications, or other works that make substantial
use of BizDiag, citation of the project and its author is also requested as a matter of scholarly and professional
attribution.

The repository includes a `CITATION.cff` file containing the preferred citation metadata. GitHub's **Cite this repository**
functionality can also be used to obtain the project's citation information.

### 21.1 APA

Pak, E. (2026). BizDiag: Research-Driven Enterprise Architecture Intelligence for Digital Strategy & Business Diagnostics [Computer software]. GitHub.

### 21.2 MLA

Pak, Ebrahim. BizDiag: Research-Driven Enterprise Architecture Intelligence for Digital Strategy & Business Diagnostics. 2026. GitHub.

### 21.3 Chicago

Pak, Ebrahim. 2026. “BizDiag: Research-Driven Enterprise Architecture Intelligence for Digital Strategy & Business Diagnostics.” Software. GitHub.

### 21.4 IEEE

[1] E. Pak, “BizDiag: Research-Driven Enterprise Architecture Intelligence for Digital Strategy & Business Diagnostics,” version 2.0.0, software, 2026. [Online]. Available: https://github.com/ebrahimpak/BizDiag.


The `CITATION.cff` file is the authoritative source for the project's citation metadata. If the citation information in
this document differs from the current `CITATION.cff`, please use the information provided in `CITATION.cff`.

---

## 22. License

Copyright © 2026 Ebrahim Pak

BizDiag is free software distributed under the CeCILL-B Free Software License, Version 1.0.

The license is available in English and French:

- [LICENSE — English](LICENSE)
- [LICENSE-FR — Français](LICENSE-FR)

The official CeCILL-B license and related information are maintained by the organizations that created the CeCILL 
family of licenses: CEA, CNRS, and Inria.

Third-party components included with, distributed with, or used by BizDiag may be subject to their own licenses and 
terms. Such components remain governed by their respective licenses. Please refer to the relevant component 
documentation, license files, and notices.

Attribution and Redistribution

If BizDiag or any portion of its source code is incorporated into another software product or work, the applicable 
copyright, licensing, and attribution notices must be preserved and reproduced in accordance with the CeCILL-B license.

Redistribution of BizDiag does not grant any right to remove, obscure, or misrepresent the authorship or 
intellectual-property notices associated with the original software.

Use of BizDiag does not constitute an endorsement by Ebrahim Pak of any derived product, organization, service, or 
commercial offering.

**No Warranty**

BizDiag is distributed under the warranty and liability conditions specified by the CeCILL-B license.

The software is provided under the terms of that license, and users and redistributors are responsible for 
determining its suitability for their particular technical, operational, security, and business requirements.

---

## 23. Project

BizDiag  
Intelligent Enterprise Architecture & Digital Strategy Automation

Created and maintained by Ebrahim Pak.

The project is developed as an open-source foundation for Enterprise Architecture automation, architecture intelligence,
and related professional services.

---

## 24. Related Documentation

Detailed documentation for the major analysis modules:

- [Business-IT Alignment and Misalignment Detection](Business_IT_Alignment/BUSINESS-IT_ALIGNMENT_DOCUMENTATION.md)
- [Capability-Based Planning (CBP) Suite](Capability_Based_Planning/CBP_SUITE_DOCUMENTATION.md)
- [UML-Inspired View Module](UML/UML_MODULE_DOCUMENTATION.md)
- [BizModelCanvas Module](BizModelCanvas/BIZMODELCANVAS_DOCUMENTATION.md)
- [DocMaker Module](DocMaker/DOCMAKER_DOCUMENTATION.md)

---

## 25. Disclaimer

BizDiag provides analytical, automation, and decision-support capabilities.

Outputs generated by automated analyses or AI-infused functionality should be reviewed by qualified users and
interpreted in the context of the organization's architecture, business objectives, and available information.

BizDiag does not replace professional Enterprise Architecture judgment or organizational decision-making.

---

## 26. Author

**Ebrahim Pak, BA, MA, MSc**

**Executive Experience:** Ebrahim Pak is an AI Enterprise Enginneer, with Over 24 years of experience in Chief 
Information Officer (CIO) roles, including approximately 14 years of C-suite executive leadership, with extensive 
involvement in corporate management, strategic planning, and organizational development.

**Strategic Management & Business Consulting:** Extensive experience in formulating and implementing traditional and 
digital business strategies, drawing particularly on Blue Ocean Strategy principles and Business-IT alignment. 
Experienced in designing and developing business and revenue models aligned with corporate strategy, identifying new 
market opportunities, and translating strategic objectives into actionable business initiatives. Also experienced in 
providing management consultancy and strategic advisory services to small and medium-sized enterprises (SMEs).

**Academic Background:** MSc in Information Technology Management – Digital Business, alongside academic qualifications 
at BA and MA levels.

**Professional Interests:** Enterprise Architecture Intelligence; Digital Strategy; Business Model Innovation; Strategic 
Management; Digital Transformation; Artificial Intelligence; Network Programming and Distributed Computing; Industrial 
Marketing.

**Project:** Founder, Creator, and Sole Developer of BizDiag — a research-driven enterprise architecture intelligence 
for digital strategy software suite, developed to bridge the gap between Enterprise Architecture, business strategy, 
and actionable organizational insights.

---

## 27. References

[1] The Open Group, *ArchiMate® 3.2 Specification*, Berkshire, U.K., 2022,
     p. 183.

[2] O. Noran, “A Decision Support Framework for Collaborative Networks,”
    *International Journal of Production Research*, vol. 47, no. 17,
    pp. 4813–4832, 2009.

[3] J. Recker, *Scientific Research in Information Systems: A Beginner’s
     Guide*. Cham, Switzerland: Springer Nature Switzerland, 2021.

[4] A. R. Hevner, S. T. March, J. Park, and S. Ram, “Design Science in
     Information Systems Research,” *MIS Quarterly*, vol. 28, no. 1,
     pp. 75–105, 2004.

[5] S. Buckl, F. Matthes, and C. M. Schweda, “Classifying Enterprise
    Architecture Analysis Approaches,” in *Proc. Int. Workshop on Enterprise
    Interoperability*, 2009.

[6] K. D. Niemann, *From Enterprise Architecture to IT Governance*. Springer,
    2006.

[7] R. Wagter, H. A. Proper, and D. Witte, “A Practice-Based Framework for
     Enterprise Coherence,” in *PRET 2013*, Lecture Notes in Business
     Information Processing, vol. 151, pp. 77–95. Springer, 2012.

[8] J. C. Henderson and N. Venkatraman, “Strategic Alignment: Leveraging
    Information Technology for Transforming Organizations,” *IBM Systems
    Journal*, vol. 32, no. 1, pp. 4–16, 1993.

[9] G. Carvalho and P. Sousa, “Business and Information Systems MisAlignment
    Model (BISMAM): An Holistic Model Leveraged on Misalignment and Medical
    Sciences Approaches,” in *Proc. 3rd Int. Workshop on Business/IT Alignment
    and Interoperability (BUSITAL ’08)*, CEUR Workshop Proceedings, vol. 336,
    pp. 104–119, 2008.

[10] C. M. Pereira and P. Sousa, “Enterprise Architecture: Business and IT
    Alignment,” in *Proc. 2005 ACM Symp. Applied Computing*, pp. 1344–1345,
    2005.

[11] P. Sousa, C. M. Pereira, and J. A. Marques, “Enterprise Architecture
    Alignment Heuristics,” *Microsoft Architects Journal*, vol. 4,
    pp. 34–39, 2005.

[12] J. Luftman, “Assessing Business-IT Alignment Maturity,” *Communications
     of the Association for Information Systems*, vol. 4, Art. no. 14, 2000,
     doi: 10.17705/1CAIS.00414.

[13] F. Kitsios, G. Kyriakopoulou, and M. Kamariotou, “Exploring Business
     Strategy Modelling with ArchiMate: A Case Study Approach,” *Information*,
     vol. 13, no. 1, Art. no. 31, 2022, doi: 10.3390/info13010031.

[14] P. André, A. Benjilany, H. Bruneliere, and D. Tamzalit, “Assessing
     Operational Business-IT Alignment for Architecture Improvement,” in
     *Advances in Information Systems Development: Exploring New Horizons and
     Opportunities*, Lecture Notes in Information Systems and Organisation,
     vol. 77, pp. 231–253. Springer, 2025, doi: 10.1007/978-3-031-87880-0_12.

[15] D. Őri, “An Artifact-Based Framework for Business-IT Misalignment Symptom
    Detection,” in *Perspectives in Business Informatics Research (PoEM
    2016)*, Lecture Notes in Business Information Processing, vol. 267,
    pp. 148–163. Springer, 2016, doi: 10.1007/978-3-319-48393-1_11.

[16] Z. Szabó and D. Őri, “How Enterprise Architecture Management Can Support
     Strategic IS Planning,” in *Information Strategy Challenges in the
     Digital Era*, 11th Int. Conf. Software, Knowledge, Information
     Management and Applications (SKIMA), 2017.

[17] D. Őri, “Misalignment Symptom Detection with XML-Based Enterprise
     Architecture Model Analysis,” *Novel Directions Talk*, pp. 153–157.
     The bibliographic venue and year are not identified in the supplied
     paper copy.

[18] P. Kruchten, “Architectural Blueprints—The ‘4+1’ View Model of Software
     Architecture,” *IEEE Software*, vol. 12, no. 6, pp. 42–50, Nov. 1995.

[19] The Open Group, “The Advantages of Combining the ArchiMate®, UML®, and 
     BPMN™ Modeling Standards,” video, Modeliosoft, 2016.
     [Online]. Available: https://publications.opengroup.org/webinars/d182.

[20] C. Armstrong, J. D. Baker, I. Band, S. Courtney, H. Jonkers, V. Muchandi,
     and M. Owen, “How to Use the ArchiMate® Language with UML®,” Sep. 2013.
     [Online]. Available: https://publications.opengroup.org/w134.

[21] E. Walters, “Modeling the Business Model Canvas with the ArchiMate
     Specification: Using the ArchiMate 3.1 Specification to Model the
     Building Blocks of the Business Model Canvas,” The Open Group, Feb. 2020.
     [Online]. Available: https://publications.opengroup.org/w195.

[22] W. Engelsman, J. Gordijn, T. Haaker, M. van Sinderen, and R. Wieringa,
     “Quantitative Alignment of Enterprise Architectures with the Business
     Model,” in *Conceptual Modeling: 40th International Conference, ER 2021*,
     Lecture Notes in Computer Science, vol. 13011, pp. 189–198. Cham,
     Switzerland: Springer, 2021, doi: 10.1007/978-3-030-89022-3_16.

[23] A. Osterwalder, Y. Pigneur, G. Bernarda, and A. Smith, *Value Proposition
     Design: How to Create Products and Services Customers Want*. Hoboken,
     NJ, USA: Wiley, 2015.

[24] A. A. Choudhry, *Testing Enterprise Application Architecture Patterns*,
     M.Sc. dissertation, University of Liverpool, 2006.

[25] Modeliosoft, “[Modelio 3.6] Getting Started with ArchiMate,” video.
     [Online]. Available: https://www.youtube.com/watch?v=Ka16dax5Qa4.

[26] A. S. Bueno, M. Eisele, and N. Vinto, *Applied AI for Enterprise Java
     Development: Leveraging Generative AI, LLMs, and Machine Learning in the
     Java Enterprise*, S. Calin, M. Potter, and G. Hyman, Eds. Santa Rosa, CA,
     USA: O’Reilly Media, 2026.

[27] P. Beauvoir and J.-B. Sarrodie, “Archi, ArchiMate Modeling,” Archi.
     [Online]. Available: https://www.archimatetool.com/faq/.

[28] Eclipse Foundation, “org.eclipse.swt.widgets Package,” SWT API documentation.
     [Online]. Available:
     https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/swt/widgets/package-summary.html.

[29] Ollama, “Generate a response,” Ollama API documentation. [Online]. Available:
     https://docs.ollama.com/api/generate.

[30] Oracle, “Class ProcessBuilder,” Java SE API documentation.
     [Online]. Available:
     https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ProcessBuilder.html.

[31] Oracle, “Interface HttpURLConnection,” Java SE API documentation.
     [Online]. Available:
     https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/net/HttpURLConnection.html.

[32] Oracle, “Package java.nio.file,” Java SE API documentation.
     [Online]. Available:
     https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/package-summary.html.

[33] A. Aldea, I. E. Maria, M. Lankhorst, D. Quartel, and B. Wimsatt,
     “Capability-Based Planning: The Link between Strategy and Enterprise
     Architecture,” Nov. 2016. [Online]. Available:
     https://publications.opengroup.org/d183.

[34] R. Karami, “Capability-Based Planning in 7 Moves!” LinkedIn, Dec. 21,
     2022. [Online]. Available:
     https://www.linkedin.com/pulse/capability-based-planning-7-moves-reza-karami/.

[35] The Open Group, “Capability-Based Planning Supporting Project/Portfolio
     and Digital Capabilities Mapping Using the TOGAF® and ArchiMate®
     Standards,” Jul. 16, 2019. [Online]. Available:
     https://publications.opengroup.org/g193.

[36] J. Laudicina, “Business Model to Capability Building,” Medium, Apr. 3,
     2023. [Online]. Available:
     https://medium.com/@jlaudicina/business-model-to-capability-building-b504c0c89059.

[37] SAP LeanIX, “Best Practices to Define Business Capability Maps,” n.d.
     [Online]. Available:
     https://www.leanix.net/en/download/best-practices-to-define-business-capability-maps.

[38] J. Laudicina, “Capability Investment Planning: Use a Build vs. Buy
     9-Box,” Analyst’s Corner, Medium, Jan. 31, 2023. [Online]. Available:
     https://medium.com/analysts-corner/capability-investment-planning-use-a-build-vs-buy-9-box-12971a342f7d.

[39] The Open Group, *The Open Group Architecture Framework (TOGAF)*. The
    foundational paper uses TOGAF as the basis for its Table 3 artifact
    catalogue.
