<p align="center">
  <a href="https://corestory.ai"><img src="https://raw.githubusercontent.com/corestory-customer-success/.github/main/docs/images/corestory-banner.png" alt="CoreStory" width="480" /></a>
</p>

<h1 align="center">Customer Success</h1>

<p align="center">
  Tools, playbooks, processes, demos and documentation the Customer Success organization uses to deliver<br/>
  <a href="https://corestory.ai">CoreStory</a>-powered modernization projects and proofs of value.
</p>

---

## <img src="https://raw.githubusercontent.com/corestory-customer-success/.github/main/docs/images/corestory-icon.png" alt="" width="28" align="absmiddle" /> About

The CoreStory Customer Success organization helps customers understand legacy systems and modernize them with **CoreStory** (the reverse-engineered spec and intelligence model), **Claude Code** (agentic implementation) and **VS Code** (IDE and review surface).

This GitHub organization is where that work lives. The repositories below fall into six groups:

| Group | What you will find |
| --- | --- |
| 📘 **Playbooks** | Runnable, step-by-step guides for a specific target technology |
| 🧭 **Processes** | Specifications of how a modernization program runs |
| 🧰 **Tools** | Software and skills that drive CoreStory and track delivery |
| 🏦 **Demos** | Demo codebases and modernization examples |
| 🧪 **Examples** | Case studies built from real ingestion exercises |
| 📚 **Documentation** | Guides and references |

---

## 📘 Playbooks

<table>
<tr>
<td width="50%" valign="top">

### [Java & Drools Modernization Playbook](https://github.com/corestory-customer-success/java-drools-modernization-playbook)
Modernize a legacy system into **Quarkus or Spring Boot** micro-services whose business rules are open-source **Drools** (DRL). Provision, prepare, analyze, build the spec set, run slices or pods, and prove the result.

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

## 🧭 Processes

<table>
<tr>
<td width="50%" valign="top">

### [Hybrid Spec-Driven Modernization Process](https://github.com/corestory-customer-success/hybrid-spec-driven-modernization-process)
The **default process** for new programs. A spec of a process: what a modernization must do, who does it, what each step produces and what must be true before work moves on. Includes a section for generating client proposals.

</td>
<td width="50%" valign="top">

### [Pod-Driven Modernization Process](https://github.com/corestory-customer-success/pod-driven-modernization-process)
The alternative process. An approved spec set, then **pods** that each own one domain and run on sprints and stories. Describes how the CoreStory forward-engineering playbooks build a system.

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

## 🧰 Tools

<table>
<tr>
<td width="50%" valign="top">

### [CLU](https://github.com/corestory-customer-success/clu)
A cross-platform **command-line interface to CoreStory**, written in Rust. Drive and monitor the ingestion pipeline end to end: project status, ingestion history, processing metrics and more, against the REST API and MCP server.

</td>
<td width="50%" valign="top">

### [CoreStory Skills Bundle](https://github.com/corestory-customer-success/corestory-skills-bundle)
**Claude Code skills** for code-modernization work, so a whole delivery pod runs the same skills the same way: ingest code, reverse-engineer specs, plan tests, compose tickets, implement test-first and verify equivalence.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [CoreStory Modernization Dashboard](https://github.com/corestory-customer-success/corestory-modernization-dashboard)
A standalone, customer-hosted dashboard for forward-engineering projects. Shows where knowledge came from, how far each project has got and what it produced. React + FastAPI; deploys with Docker Compose, Kubernetes or OpenShift.

</td>
<td width="50%" valign="top">

### [CoreStory Local Dev](https://github.com/corestory-customer-success/corestory-local-dev)
Run a complete **CoreStory on your own machine** (Minikube, Docker or OpenShift Local) from one repo, one config and one command line. For demos, evaluations, pilots and test setups.

</td>
</tr>
</table>

## 🏦 Demos

<table>
<tr>
<td width="33%" valign="top">

### [Core Banking (COBOL) Demo](https://github.com/corestory-customer-success/core-banking-cobol-demo)
A synthetic z/OS-style core banking system in **COBOL, CICS, DB2, JCL and VSAM**. The legacy source codebase for the modernization demos. Batch programs build and run locally with GnuCOBOL.

</td>
<td width="33%" valign="top">

### [Core Banking (Drools) Demo](https://github.com/corestory-customer-success/core-banking-drools-demo)
The COBOL system modernized into **Quarkus** micro-services with **Drools** rules, using CoreStory as the source of knowledge. Includes a pod plan, rule inventory and forward-engineering dashboard.

</td>
<td width="33%" valign="top">

### [Core Banking (ODM) Demo](https://github.com/corestory-customer-success/core-banking-odm-demo)
The same COBOL system modernized into **Spring Boot** micro-services with **IBM ODM 9.6.0** rules and the Rule Execution Server pattern. Includes a pod plan, rule inventory and dashboard.

</td>
</tr>
</table>

## 🧪 Examples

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

## 📚 Documentation

<table>
<tr>
<td width="50%" valign="top">

### [Document Repository](https://github.com/corestory-customer-success/document-repository)
The central home for CoreStory documents in PDF and Markdown: CLU vs Direct API/MCP, Drools, IBM Bob & CoreStory, keys/tokens/secrets, the MCP tools reference, and the Hybrid and Pod-Driven process documents.

</td>
<td width="50%" valign="top">

</td>
</tr>
</table>

---

## How the pieces fit together

```
  Process  ──▶  Playbook  ──▶  Project  ──▶  Dashboard
 (what to do)  (how, for a    (a demo or      (proof of what
               target stack)   customer build) was delivered)
        ▲            ▲              ▲
        └── Templates ┘     Skills bundle + CLU + Local Dev
```

1. Choose a **process** (Hybrid by default, or Pod-Driven).
2. Follow the **playbook** for your target stack, or create one from the template.
3. Use **CLU**, the **skills bundle** and **local dev** to drive CoreStory and Claude Code.
4. Register the project in the **dashboard** to show where knowledge came from and what was produced.

## Contributing

To add or update a repository panel, edit this README: copy a panel into the right group, then set its name, link and one-paragraph description. Open a pull request for review.
