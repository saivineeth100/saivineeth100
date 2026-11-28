<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
    <img alt="Sai Vineeth Tallapudi - Full Stack Developer and FinTech Systems Architect" src="./assets/hero-light.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://www.saivineeth.com"><img src="https://img.shields.io/badge/Website-saivineeth.com-0F172A?style=flat-square&logo=googlechrome&logoColor=white" alt="Website" /></a>
  <a href="https://accountingcompanion.com/"><img src="https://img.shields.io/badge/Founder-Accounting_Companion-1E276B?style=flat-square" alt="Accounting Companion" /></a>
  <a href="https://github.com/Accounting-Companion"><img src="https://img.shields.io/badge/Org-@Accounting--Companion-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub Org" /></a>
  <a href="https://www.linkedin.com/in/saivineeth/"><img src="https://img.shields.io/badge/LinkedIn-saivineeth-0A66C2?style=flat-square" alt="LinkedIn" /></a>
  <a href="https://www.upwork.com/freelancers/~017302067b2c34c813"><img src="https://img.shields.io/badge/Upwork-Top--Rated_%7C_100%25_JSS-14A800?style=flat-square&logo=upwork&logoColor=white" alt="Upwork" /></a>
  <a href="mailto:contact@saivineeth.com"><img src="https://img.shields.io/badge/Email-contact@saivineeth.com-0284C7?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<p align="center">
  <a href="https://www.nuget.org/packages/TallyConnector"><img src="https://img.shields.io/nuget/dt/TallyConnector?style=flat-square&logo=nuget&label=TallyConnector%20NuGet&color=004880" alt="TallyConnector NuGet Downloads" /></a>
  <a href="https://github.com/Accounting-Companion/TallyConnector"><img src="https://img.shields.io/github/stars/Accounting-Companion/TallyConnector?style=flat-square&logo=github&label=TallyConnector%20Stars&color=1E276B" alt="TallyConnector GitHub Stars" /></a>
  <a href="https://marketplace.visualstudio.com/items?itemName=saivineeth.tally-tdl"><img src="https://vsmarketplacebadges.dev/installs-short/saivineeth.tally-tdl.svg?style=flat-square&label=Tally%20TDL%20VS%20Code&color=0284C7" alt="Tally TDL VS Code Installs" /></a>
  <a href="https://marketplace.visualstudio.com/items?itemName=saivineeth.frappe-vscode"><img src="https://vsmarketplacebadges.dev/installs-short/saivineeth.frappe-vscode.svg?style=flat-square&label=Frappe%20VS%20Code&color=0089FF" alt="Frappe VS Code Installs" /></a>
</p>

---

### About Me

I bridge **accounting and statutory compliance domain rigor** (CA IPCC & 3-Year Audit Articleship completed) with **5+ years of full-stack and .NET systems engineering**. I build high-performance developer SDKs, local-first AI financial automation platforms, and enterprise ERP integrations.

- **Founder & Principal Architect at [Accounting Companion](https://accountingcompanion.com/)**: Building local-first financial automation (`TACOM`), incremental ERP-to-SQL replication (`SyncTally`), and AI Model Context Protocol (MCP) infrastructure.
- **Open-Source Maintainer**: Creator of [`TallyConnector`](https://github.com/Accounting-Companion/TallyConnector) (`24,000+` NuGet downloads), [`ERPNextDotNet`](https://github.com/Accounting-Companion/ERPNextDotNet), and VS Code extensions for TDL and Frappe developers.
- **Global Systems Consultant**: Top-Rated on [Upwork](https://www.upwork.com/freelancers/~017302067b2c34c813) with a **100% Job Success Score**, **4.9★ across 20 reviews**, and **33+ completed projects** across Saudi Arabia (ZATCA Phase II), Europe, the US, and India.
- **Core Engineering Focus**: C# 14 / .NET 10, Roslyn Incremental Source Generators, Native AOT, `AssemblyLoadContext` plugin SDKs, Angular 22, React, WinUI 3 / WPF, and Python (Django).

---

### Flagship Products & Open Source

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Accounting-Companion/TallyConnector">TallyConnector</a></h4>
      <p><strong>Open-Source C# / .NET SDK &amp; Roslyn Source Generator</strong></p>
      <p>Strongly-typed .NET abstraction layer over TallyPrime and Tally.ERP 9 XML APIs with <strong>24,000+ NuGet downloads</strong> across <code>TallyConnector.Core</code>, <code>Models</code>, and <code>TDLReportSourceGenerator</code>. Uses Roslyn Incremental Source Generators in v3.0+ for compile-time TDL report and XML serializer generation with zero reflection and Native AOT readiness.</p>
      <p><code>C#</code> <code>.NET 8/9/10</code> <code>Roslyn</code> <code>Native AOT</code> <code>NuGet</code></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://tacom.accountingcompanion.com/">Tally Companion (TACOM)</a></h4>
      <p><strong>Local-First REST API, Desktop Shell &amp; AI MCP Server</strong></p>
      <p>Multi-platform daemon and desktop suite on Kestrel (<code>localhost:4600</code>) covering 19 Master types, a Multi-Mode Voucher Engine, and a 5-stage double-entry validation pipeline. Features <code>&lt;20ms</code> selective TDL projections (95% smaller payloads), an isolated <code>AssemblyLoadContext</code> plugin SDK, and a <strong>27-tool / 11-prompt MCP server</strong> for private local financial audits.</p>
      <p><code>C# 14</code> <code>.NET 10</code> <code>WinUI 3</code> <code>WPF</code> <code>Angular 22</code> <code>MCP</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://synctally.accountingcompanion.com/">SyncTally (Tally Sync)</a></h4>
      <p><strong>High-Speed Tally-to-Relational SQL Replication Engine</strong></p>
      <p>Non-blocking background daemon exporting hierarchical TallyPrime and Tally.ERP 9 data into normalized relational schemas across PostgreSQL, SQL Server, MySQL/MariaDB, and SQLite. Uses <code>AlterID</code> watermarks for <strong>1,000+ records/sec</strong> initial ingestion and sub-second delta syncs with automatic DDL, key, and index provisioning.</p>
      <p><code>C#</code> <code>.NET</code> <code>EF Core</code> <code>PostgreSQL</code> <code>SQL Server</code> <code>MySQL</code></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://www.upwork.com/freelancers/~017302067b2c34c813">Enterprise FinTech &amp; Full-Stack Systems</a></h4>
      <p><strong>33+ Production Client Deliveries (100% JSS | 4.9★)</strong></p>
      <p>Architected end-to-end <strong>ZATCA Phase-II (Fatoora)</strong> e-invoicing compliance middleware (CSID onboarding, UBL 2.1 XML, ECDSA signing, SHA-256 hashing, TLV QR encoding), <strong>Python/Django + React</strong> bidirectional ERP sync SaaS platforms, <strong>ElectronJS / .NET</strong> desktop connectors, and <strong>ERPNext</strong> AI agent problem sets.</p>
      <p><code>ASP.NET Core</code> <code>Django</code> <code>React</code> <code>TypeScript</code> <code>ElectronJS</code></p>
    </td>
  </tr>
</table>

#### Developer Tooling & Ecosystem Repositories

| Repository | Purpose | Stack / Links |
| :--- | :--- | :--- |
| [**`tally-tdl-vscode`**](https://github.com/saivineeth100/tally-tdl-vscode) | VS Code extension for Tally Definition Language with autocomplete, semantic validation, Go-to-Definition, and XML API Playground | TypeScript • [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=saivineeth.tally-tdl) |
| [**`frappe-vscode`**](https://github.com/saivineeth100/frappe-vscode) | VS Code extension adding Frappe Framework DocType/field suggestions and workspace TreeView navigation | TypeScript • [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=saivineeth.frappe-vscode) |
| [**`ERPNextDotNet`**](https://github.com/Accounting-Companion/ERPNextDotNet) | Strongly-typed .NET REST API wrapper for integrating C# applications with ERPNext / Frappe | C# • .NET |
| [**`TallyXmlsGenerator`**](https://github.com/Accounting-Companion/TallyXmlsGenerator) | Utility tool for generating structured Tally XML definitions and schemas | C# • XML |
| [**`TallyConnector_Samples`**](https://github.com/Accounting-Companion/TallyConnector_Samples) & [**`Python_Tally`**](https://github.com/saivineeth100/Python_Tally) | Runnable C# examples, Jupyter Notebooks, and Python integration guides for Tally XML APIs | C# • Python |

---

### Technical Stack

| Domain | Technologies & Patterns |
| :--- | :--- |
| **Languages** | ![C#](https://img.shields.io/badge/C%23_14-512BD4?style=flat-square) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![TDL](https://img.shields.io/badge/Tally_TDL-1E276B?style=flat-square) ![XAML](https://img.shields.io/badge/XAML-0C54C2?style=flat-square) |
| **Backend & Systems** | ![.NET](https://img.shields.io/badge/.NET_10-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core_%2F_Kestrel-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![Roslyn](https://img.shields.io/badge/Roslyn_Source_Generators-0F172A?style=flat-square) ![Native AOT](https://img.shields.io/badge/Native_AOT-1E276B?style=flat-square) ![EF Core](https://img.shields.io/badge/EF_Core-512BD4?style=flat-square) ![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) |
| **Frontend, Desktop & Mobile** | ![Angular](https://img.shields.io/badge/Angular_22-DD0031?style=flat-square&logo=angular&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![WinUI 3](https://img.shields.io/badge/WinUI_3-0078D4?style=flat-square) ![WPF](https://img.shields.io/badge/WPF_MVVM-0078D4?style=flat-square) ![Electron](https://img.shields.io/badge/ElectronJS-47848F?style=flat-square&logo=electron&logoColor=white) ![.NET MAUI](https://img.shields.io/badge/.NET_MAUI-512BD4?style=flat-square) ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) |
| **AI, Data & DevOps** | ![MCP](https://img.shields.io/badge/Model_Context_Protocol_%28MCP%29-0284C7?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Power BI](https://img.shields.io/badge/Power_BI-B45309?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) |
| **FinTech & ERP Domain** | `TallyPrime XML & TDL` • `ZATCA Phase-II (ECDSA / UBL 2.1)` • `ERPNext / Frappe` • `Double-Entry Ledger Invariants` • `GST & Statutory Audit` |

---

### Certifications

| Certification / Specialization | Issuer | Year / Verification |
| :--- | :--- | :--- |
| **Microsoft Certified: Fabric Analytics Engineer Associate (DP-600)** | Microsoft | 2025 |
| **SAP Certified - Back-End Developer - ABAP Cloud** | SAP | [Credly Verified](https://www.credly.com/badges/78e1e5a4-1bd6-4293-8ca8-4e529df20cd7) |
| **Getting Started with Google Gemini API** | Google DeepMind | [May 2026](https://www.coursera.org/account/accomplishments/verify/ZPNAFQYEFDAN) |
| **C# Programming Fundamentals and Development Environment** | Microsoft | [Apr 2026](https://www.coursera.org/account/accomplishments/verify/K9NKS99UWX6Y) |
| **Introduction to GitHub Copilot** | Microsoft | [Nov 2025](https://www.coursera.org/account/accomplishments/verify/Q8WQ7BCM9DCP) |
| **Start Writing Prompts like a Pro** | Google | [Aug 2025](https://www.coursera.org/account/accomplishments/verify/BF4PHZ6VS6D6) |
| **GenAI for Executives & Business Leaders: An Introduction** | IBM | [May 2024](https://www.coursera.org/account/accomplishments/verify/SEPGRD849YKZ) |
| **Financial Business Accounting and MIS Reports** | Tally Education & Distribution Services Pvt. Ltd. | [May 2024](https://www.coursera.org/account/accomplishments/verify/W9LPKBEAMVR7) |
| **Google IT Automation with Python Professional Certificate** <em>(Specialization)</em> | Google | [Sep 2020](https://www.coursera.org/account/accomplishments/specialization/ZF4QJ8TH5GPU) |
| **Google IT Support Professional Certificate** <em>(Specialization)</em> | Google | [Sep 2020](https://www.coursera.org/account/accomplishments/specialization/AB4QJJMXCDPL) |
| **Excel Skills for Business Specialization** | Macquarie University | [Jul 2020](https://www.coursera.org/account/accomplishments/specialization/3HRQLTKSF4BE) |

<details>
  <summary><strong>View all 33 verified Coursera course certificates</strong></summary>
  <br />
  <table>
    <thead>
      <tr>
        <th align="left">Course Certificate</th>
        <th align="left">Issuer</th>
        <th align="left">Completed / Verify</th>
      </tr>
    </thead>
    <tbody>
      <tr><td>Getting Started with Google Gemini API</td><td>Google DeepMind</td><td><a href="https://www.coursera.org/account/accomplishments/verify/ZPNAFQYEFDAN">May 2026</a></td></tr>
      <tr><td>C# Programming Fundamentals and Development Environment</td><td>Microsoft</td><td><a href="https://www.coursera.org/account/accomplishments/verify/K9NKS99UWX6Y">Apr 2026</a></td></tr>
      <tr><td>Introduction to GitHub Copilot</td><td>Microsoft</td><td><a href="https://www.coursera.org/account/accomplishments/verify/Q8WQ7BCM9DCP">Nov 2025</a></td></tr>
      <tr><td>Start Writing Prompts like a Pro</td><td>Google</td><td><a href="https://www.coursera.org/account/accomplishments/verify/BF4PHZ6VS6D6">Aug 2025</a></td></tr>
      <tr><td>GenAI for Executives &amp; Business Leaders: An Introduction</td><td>IBM</td><td><a href="https://www.coursera.org/account/accomplishments/verify/SEPGRD849YKZ">May 2024</a></td></tr>
      <tr><td>Financial Business Accounting and MIS Reports</td><td>Tally Education &amp; Distribution Services Pvt. Ltd.</td><td><a href="https://www.coursera.org/account/accomplishments/verify/W9LPKBEAMVR7">May 2024</a></td></tr>
      <tr><td>Small Business Marketing Using YouTube</td><td>Coursera</td><td><a href="https://www.coursera.org/account/accomplishments/verify/V6B6HWS37B6U">May 2022</a></td></tr>
      <tr><td>Data Science Foundations: Tools, Careers &amp; Real-World Applications</td><td>IBM</td><td><a href="https://www.coursera.org/account/accomplishments/verify/F7XA244R89UW">May 2022</a></td></tr>
      <tr><td>Python for Data Science &amp; AI: Hands-On Development</td><td>IBM</td><td><a href="https://www.coursera.org/account/accomplishments/verify/UVVQ2PAQEUBV">May 2022</a></td></tr>
      <tr><td>Python Project for Data Science</td><td>IBM</td><td><a href="https://www.coursera.org/account/accomplishments/verify/AS2BA49EUJNW">Apr 2022</a></td></tr>
      <tr><td>Foundations: Data, Data, Everywhere</td><td>Google</td><td><a href="https://www.coursera.org/account/accomplishments/verify/JW4FGAXBH2XC">Jan 2022</a></td></tr>
      <tr><td>IT Security: Defense against the digital dark arts</td><td>Google</td><td><a href="https://www.coursera.org/account/accomplishments/verify/KAM542Y6DAX4">Sep 2020</a></td></tr>
      <tr><td>System Administration and IT Infrastructure Services</td><td>Google</td><td><a href="https://www.coursera.org/account/accomplishments/verify/H5J3LY75RRBL">Sep 2020</a></td></tr>
      <tr><td>Configuration Management and the Cloud</td><td>Google</td><td><a href="https://www.coursera.org/account/accomplishments/verify/QCHCPLK3AH7S">Sep 2020</a></td></tr>
      <tr><td>Troubleshooting and Debugging Techniques</td><td>Google</td><td><a href="https://www.coursera.org/account/accomplishments/verify/ZTAZ4XWYUBJR">Sep 2020</a></td></tr>
      <tr><td>Automating Real-World Tasks with Python</td><td>Google</td><td><a href="https://www.coursera.org/account/accomplishments/verify/UXMXDNPT4JB3">Sep 2020</a></td></tr>
      <tr><td>The Bits and Bytes of Computer Networking</td><td>Google</td><td><a href="https://www.coursera.org/account/accomplishments/verify/62A7RHWYTCBJ">Sep 2020</a></td></tr>
      <tr><td>Introduction to Git and GitHub</td><td>Google</td><td><a href="https://www.coursera.org/account/accomplishments/verify/7ZYYC3V5QHW4">Sep 2020</a></td></tr>
      <tr><td>Using Python to Interact with the Operating System</td><td>Google</td><td><a href="https://www.coursera.org/account/accomplishments/verify/H2GJDNXN3UJC">Sep 2020</a></td></tr>
      <tr><td>Technical Support Fundamentals</td><td>Google</td><td><a href="https://www.coursera.org/account/accomplishments/verify/6VAQ7CH4D64W">Sep 2020</a></td></tr>
      <tr><td>Operating Systems and You: Becoming a Power User</td><td>Google</td><td><a href="https://www.coursera.org/account/accomplishments/verify/48KHKN2MHHV6">Sep 2020</a></td></tr>
      <tr><td>Interactivity with JavaScript</td><td>University of Michigan</td><td><a href="https://www.coursera.org/account/accomplishments/verify/CB33ZJS8L2PK">Sep 2020</a></td></tr>
      <tr><td>Advanced Styling with Responsive Design</td><td>University of Michigan</td><td><a href="https://www.coursera.org/account/accomplishments/verify/J7GBRFRWQVAJ">Sep 2020</a></td></tr>
      <tr><td>Crash Course on Python</td><td>Google</td><td><a href="https://www.coursera.org/account/accomplishments/verify/DEBHJ8QAQM7Z">Sep 2020</a></td></tr>
      <tr><td>Introduction to CSS3</td><td>University of Michigan</td><td><a href="https://www.coursera.org/account/accomplishments/verify/4MPC2UTNX6XM">Sep 2020</a></td></tr>
      <tr><td>Programming for Everybody (Getting Started with Python)</td><td>University of Michigan</td><td><a href="https://www.coursera.org/account/accomplishments/verify/LPGVA2H4K6V5">Aug 2020</a></td></tr>
      <tr><td>Building Web Applications in Django</td><td>University of Michigan</td><td><a href="https://www.coursera.org/account/accomplishments/verify/63CTZC73687X">Aug 2020</a></td></tr>
      <tr><td>Introduction to HTML5</td><td>University of Michigan</td><td><a href="https://www.coursera.org/account/accomplishments/verify/ZCZ9QGJG59GT">Jul 2020</a></td></tr>
      <tr><td>Web Application Technologies and Django</td><td>University of Michigan</td><td><a href="https://www.coursera.org/account/accomplishments/verify/Y4L5JYHAFP5T">Jul 2020</a></td></tr>
      <tr><td>Excel Skills for Business: Advanced</td><td>Macquarie University</td><td><a href="https://www.coursera.org/account/accomplishments/verify/GGESHWYY7X7X">Jul 2020</a></td></tr>
      <tr><td>Excel Skills for Business: Essentials</td><td>Macquarie University</td><td><a href="https://www.coursera.org/account/accomplishments/verify/5BF4J9EDKZ9B">Jul 2020</a></td></tr>
      <tr><td>Excel Skills for Business: Intermediate II</td><td>Macquarie University</td><td><a href="https://www.coursera.org/account/accomplishments/verify/HWWUQX5Y5VVK">Jul 2020</a></td></tr>
      <tr><td>Excel Skills for Business: Intermediate I</td><td>Macquarie University</td><td><a href="https://www.coursera.org/account/accomplishments/verify/9UNJFKE2Z7XW">Jul 2020</a></td></tr>
    </tbody>
  </table>
</details>

---

<p align="center">
  <strong>Open to FinTech architecture consulting, senior .NET / full-stack engineering roles, and open-source collaboration.</strong><br />
  <a href="mailto:contact@saivineeth.com">contact@saivineeth.com</a> &bull;
  <a href="https://www.linkedin.com/in/saivineeth/">LinkedIn</a> &bull;
  <a href="https://www.upwork.com/freelancers/~017302067b2c34c813">Upwork</a> &bull;
  <a href="https://accountingcompanion.com/">Accounting Companion</a>
</p>
