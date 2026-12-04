<p align="center">
  <a href="https://corestory.ai"><img src="https://raw.githubusercontent.com/corestory-customer-success/.github/main/docs/images/corestory-banner.png" alt="CoreStory" width="480" /></a>
</p>

<h1 align="center">Customer Success</h1>


## <img src="https://raw.githubusercontent.com/corestory-customer-success/.github/main/docs/images/corestory-icon.png" alt="" width="28" align="absmiddle" /> About

The CoreStory Customer Success organization helps customers understand legacy systems and modernize them with **CoreStory** (the reverse-engineered spec and intelligence model), **Claude Code** (agentic implementation) and **VS Code** (IDE and review surface).

Here you will find the tools, playbooks, processes, demos and documentation we use to deliver [CoreStory](https://corestory.ai)-powered modernization projects and proofs of value.

---

## 📘 Playbooks<br/><small><small><small>Runnable, step-by-step guides for a specific target technology</small></small></small>

<table>
<tr>
<td width="50%" valign="top">

### [Java & Drools Modernization Playbook](https://github.com/corestory-customer-success/java-drools-modernization-playbook)
Modernize a legacy system into **Quarkus or Spring Boot** micro-services whose business rules are open-source **Drools** (DRL). Provision, prepare, analyze, build the spec set, deliver under the project's process, and prove the result.

</td>
<td width="50%" valign="top">

### [Java & IBM ODM Modernization Playbook](https://github.com/corestory-customer-success/java-odm-modernization-playbook)
Modernize a legacy system into **Spring Boot** micro-services whose rules are **IBM Operational Decision Manager 9.6.0** (BAL, decision tables, ruleflows), run by Rule Execution Server or embedded.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Modernization Playbook Template](https://github.com/corestory-customer-success/modernization-playbook-template)
The finished machinery of a CoreStory forward-engineering playbook with the target technology taken out. Use it to create a playbook for a **new target stack**.

</td>
<td width="50%" valign="top">

</td>
</tr>
</table>

## 🧭 Processes<br/><small><small><small>Specifications of how a modernization program runs</small></small></small>

<table>
<tr>
<td width="50%" valign="top">

### [Hybrid Spec-Driven Modernization Process](https://github.com/corestory-customer-success/hybrid-spec-driven-modernization-process)
The **default process** for new programs. A spec of a process: what a modernization must do, who does it, what each step produces and what must be true before work moves on. Includes a section for generating client proposals.

</td>
<td width="50%" valign="top">

### [Ticket-Driven Modernization Process](https://github.com/corestory-customer-success/ticket-driven-modernization-process)
A legacy process. Developer-ready tickets grounded in both legacy and target code, each approved, built test-first, and independently verified, then audited per scope.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Modernization Process Template](https://github.com/corestory-customer-success/modernization-process-template)
Start here to write a **new process**. Scaffold your own repository (with Claude, a script, or as a GitHub template) with the structure, PDF build and dashboard files already in place.

</td>
<td width="50%" valign="top">

</td>
</tr>
</table>

## 🧰 Tools<br/><small><small><small>Software and skills that drive CoreStory and track delivery</small></small></small>

<table>
<tr>
<td width="50%" valign="top">

### [CoreStory Modernization Dashboard](https://github.com/corestory-customer-success/corestory-modernization-dashboard)
A standalone, customer-hosted dashboard for forward-engineering projects. Shows where knowledge came from, how far each project has got and what it produced. React + FastAPI; deploys with Docker Compose, Kubernetes or OpenShift.

</td>
<td width="50%" valign="top">

### [CLU](https://github.com/corestory-customer-success/clu)
A cross-platform **command-line interface to CoreStory**, written in Rust. Drive and monitor the ingestion pipeline end to end: project status, ingestion history, processing metrics and more, against the REST API and MCP server.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [CoreStory Skills Bundle](https://github.com/corestory-customer-success/corestory-skills-bundle)
**Claude Code skills** for code-modernization work, so a whole delivery pod runs the same skills the same way: ingest code, reverse-engineer specs, plan tests, compose tickets, implement test-first and verify equivalence.

</td>
<td width="50%" valign="top">

### [CoreStory Local Dev](https://github.com/corestory-customer-success/corestory-local-dev)
Run a complete **CoreStory on your own machine** (Minikube, Docker or OpenShift Local) from one repo, one config and one command line. For demos, evaluations, pilots and test setups.

</td>
</tr>
</table>

## 🏦 Demos<br/><small><small><small>Demo codebases and modernization examples</small></small></small>

<table>
<tr>
<td width="33%" valign="top">

### [Core Banking (COBOL) Demo](https://github.com/corestory-customer-success/core-banking-cobol-demo)
A synthetic z/OS-style core banking system in **COBOL, CICS, DB2, JCL and VSAM**. The legacy source codebase for the modernization demos. Batch programs build and run locally with GnuCOBOL.

</td>
<td width="33%" valign="top">

### [Core Banking (Drools) Demo](https://github.com/corestory-customer-success/core-banking-drools-demo)
The COBOL system modernized into **Quarkus** micro-services with **Drools** rules, using CoreStory as the source of knowledge. Includes a delivery plan, rule inventory and forward-engineering dashboard.

</td>
<td width="33%" valign="top">

### [Core Banking (ODM) Demo](https://github.com/corestory-customer-success/core-banking-odm-demo)
The same COBOL system modernized into **Spring Boot** micro-services with **IBM ODM 9.6.0** rules and the Rule Execution Server pattern. Includes a delivery plan, rule inventory and dashboard.

</td>
</tr>
</table>

## 🎯 Delivery<br/><small><small><small>Delivery projects as well as proof of value (POV) projects: the customer and partner engagements, and the work built for them</small></small></small>

<table>
<tr>
<td width="50%" valign="top">

### [NTT DATA](https://github.com/corestory-customer-success/ntt-data)
The working repository for the CoreStory relationship with our partner **NTT DATA**. Holds everything we use to run that relationship.

</td>
<td width="50%" valign="top">

### [NTT Lifesys Next Gen](https://github.com/corestory-customer-success/ntt-lifesys-nextgen)
The next generation of NTT's Lifesys system, forward engineered into **Java, Drools and micro-services** using CoreStory and GenAssist.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Optum CoreStory POV](https://github.com/corestory-customer-success/optum-corestory-pov)
The working repository for tracking the **Optum proof of value**: scope, progress and results of the engagement.

</td>
<td width="50%" valign="top">

### [CoreStory V3 Testing](https://github.com/corestory-customer-success/CoreStory-V3-Testing)
Tracks the **CoreStory V3 testing** effort that supports proof-of-value work.

</td>
</tr>
</table>

## 📚 Documentation<br/><small><small><small>Guides and references</small></small></small>

<table>
<tr>
<td width="50%" valign="top">

### [Document Repository](https://github.com/corestory-customer-success/document-repository)
The central home for CoreStory documents in PDF and Markdown: CLU vs Direct API/MCP, Drools, IBM Bob & CoreStory, keys/tokens/secrets, the MCP tools reference, and the process documents.

</td>
<td width="50%" valign="top">

### [CoreStory Standards](https://github.com/corestory-customer-success/corestory-standards)
The standards and best practices for how CoreStory documents are produced: the approved **PDF style** (black cover, gold accents, brand colours) and the **Claude Code skill** that builds it.

</td>
</tr>
</table>

## 🧪 Examples<br/><small><small><small>Case studies built from real ingestion exercises</small></small></small>

<table>
<tr>
<td width="50%" valign="top">

### [Pega Systems Examples](https://github.com/corestory-customer-success/pega-systems-examples)
Two case studies in ingesting a **Pega Blueprint** export (compiled rules, no readable source) into CoreStory and modernizing it to **React + Java/Drools**. Covers what CoreStory got right and what had to be rebuilt by hand.

</td>
<td width="50%" valign="top">

</td>
</tr>
</table>

---

## Contributing

To add or update a repository panel, edit this README: copy a panel into the right group, then set its name, link and one-paragraph description. Open a pull request for review.
