<div align="center">
  <a href="https://github.com/piash243">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=21&duration=3200&pause=1000&color=2563EB&center=true&vCenter=true&width=820&lines=Hi%2C+I'm+Piash+Biswas+%E2%80%94+Full-Stack+%26+Systems+Engineer;Building+Multi-Tenant+SaaS+%26+Desktop+DevOps+Tools;Rust+%E2%80%A2+Tauri+v2+%E2%80%A2+React+19+%E2%80%A2+Next.js+%E2%80%A2+Laravel" alt="Typing SVG" />
  </a>

  <p>
    <a href="https://github.com/piash243/universal-cicd-manager-showcase">
      <img src="https://img.shields.io/badge/Flagship_Product-Universal_CI%2FCD_Manager-2563EB?style=for-the-badge&logo=githubactions&logoColor=white" alt="Flagship Product" />
    </a>
    <img src="https://img.shields.io/badge/Architecture-Multi--Tenant_SaaS_%26_Desktop-10B981?style=for-the-badge&logo=tauri&logoColor=white" alt="Architecture" />
    <img src="https://img.shields.io/badge/Focus-US_%26_Global_Engineering-7C3AED?style=for-the-badge&logo=vercel&logoColor=white" alt="Focus" />
  </p>
</div>

---

### Flagship Engineering Spotlight

<table>
  <tr>
    <td width="55%" valign="top">
      <h4>
        <img src="https://img.shields.io/badge/v0.5.0_PRODUCTION-Universal_CI%2FCD_Manager-1D4ED8?style=flat-square" alt="v0.5.0" />
      </h4>
      <p>
        A high-speed native Windows desktop DevOps platform engineered with <b>Rust, Tauri v2, React 19, TypeScript & SQLite</b> that turns multi-client deployment into a safe, 1-click automated pipeline.
      </p>
      <ul>
        <li><b>SHA-256 Delta Engine:</b> Transfers only modified files (~85% faster releases).</li>
        <li><b>Preview & Compare Studio:</b> Side-by-side <code>main</code> vs. <code>preview</code> live visual QA.</li>
        <li><b>Fail-Closed Root Guard:</b> Zero cross-client overwrites on shared <code>public_html</code>.</li>
        <li><b>Enterprise Vault:</b> Hardware-backed Windows <code>DPAPI</code> credential encryption.</li>
      </ul>
      <p>
        <a href="https://github.com/piash243/universal-cicd-manager-showcase">
          <img src="https://img.shields.io/badge/Explore_Architecture_%26_Showcase-0F172A?style=for-the-badge&logo=github&logoColor=white" alt="Explore Showcase" />
        </a>
      </p>
    </td>
    <td width="45%" valign="top">
      <h4>
        <img src="https://img.shields.io/badge/PIPELINE_FLOW-Automated_Delivery-059669?style=flat-square" alt="Pipeline Flow" />
      </h4>

```mermaid
flowchart TD
    A[Local / Git Preview] -->|Visual Diff QA| B(Preview & Compare Studio)
    B -->|SHA-256 Hash Check| C{Delta Engine}
    C -->|Only Changed Files| D[cPanel / VPS / Hosting]
    C -->|Snapshot Backup| E[1-Click Instant Rollback]
    style A fill:#1e293b,stroke:#3b82f6,color:#fff
    style B fill:#1e3a8a,stroke:#60a5fa,color:#fff
    style C fill:#065f46,stroke:#34d399,color:#fff
    style D fill:#312e81,stroke:#818cf8,color:#fff
    style E fill:#4c1d95,stroke:#a78bfa,color:#fff
