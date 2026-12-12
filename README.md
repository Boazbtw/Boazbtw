<h1 align="center">Boaz</h1>
<p align="center">
  <strong>Systems, Backend &amp; Cloud Engineer</strong> — building durable primitives, async services, and reproducible AWS infrastructure.
</p>

<p align="center">
  <a href="https://github.com/Boazbtw?tab=repositories">
    <img src="https://img.shields.io/badge/Focus-Systems%20%26%20Cloud-0F172A?style=for-the-badge&logo=github&logoColor=white" alt="Focus" />
  </a>
  <img src="https://img.shields.io/badge/Runtime-Python%20%7C%20AsyncIO-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Runtime" />
  <img src="https://img.shields.io/badge/Infra-AWS%20%7C%20Docker-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="Infra" />
</p>

---

### How I Engineer

```mermaid
flowchart LR
    classDef p1 fill:#0f172a,stroke:#38bdf8,color:#f8fafc,stroke-width:2px
    classDef p2 fill:#1e1b4b,stroke:#818cf8,color:#f8fafc,stroke-width:2px
    classDef p3 fill:#064e3b,stroke:#34d399,color:#f8fafc,stroke-width:2px
    classDef p4 fill:#451a03,stroke:#fbbf24,color:#f8fafc,stroke-width:2px

    A["1. First Principles<br/>TCP • Queues • State"]:::p1 --> B["2. Async &amp; APIs<br/>FastAPI • Flask • CLI"]:::p2
    B --> C["3. Cloud &amp; Durability<br/>SQLite • S3 • IAM • CDK"]:::p3
    C --> D["4. Strict Verification<br/>Pytest • Moto • Docker"]:::p4
```

---

### Core Tech Stack

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.11+" />
  <img src="https://img.shields.io/badge/AsyncIO-TCP%20Sockets-306998?style=for-the-badge&logo=python&logoColor=white" alt="AsyncIO TCP Sockets" />
  <img src="https://img.shields.io/badge/FastAPI-Async%20APIs-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Flask-REST%20API-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/badge/Click-CLI-4B8BBE?style=for-the-badge&logo=python&logoColor=white" alt="Click" />
  <img src="https://img.shields.io/badge/Watchdog-File%20Events-2B5B84?style=for-the-badge&logo=python&logoColor=white" alt="Watchdog" />
</p>
<p align="center">
  <img src="https://img.shields.io/badge/SQLite-WAL%20Mode-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/Amazon%20S3-Boto3-FF9900?style=for-the-badge&logo=amazons3&logoColor=white" alt="Amazon S3 Boto3" />
  <img src="https://img.shields.io/badge/AWS%20IAM-Least%20Privilege-DD344C?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS IAM" />
  <img src="https://img.shields.io/badge/AWS%20CDK-IaC-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS CDK" />
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Docker-Containers-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/uv-Package%20Manager-DE5FE9?style=for-the-badge&logo=uv&logoColor=white" alt="uv" />
  <img src="https://img.shields.io/badge/Moto-AWS%20Mocking-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="Moto" />
  <img src="https://img.shields.io/badge/Pytest-Test%20Suite-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="Pytest" />
</p>

---

### Engineering Pillars

| Systems &amp; Networking | Cloud &amp; Persistence | Tooling &amp; Verification |
| :--- | :--- | :--- |
| Non-blocking `asyncio` TCP services, custom wire framing, and concurrency-safe state | Durable local WAL storage (`SQLite`), incremental `S3` sync (`Boto3`), and `CDK` IaC | Reproducible environments with `uv` &amp; `Docker`, tested offline with `Pytest` + `Moto` |
| Event-driven CLI tooling (`Click`) and real-time filesystem watchers (`Watchdog`) | Least-privilege `IAM` policies and containerized read-only mount patterns | Strict static checks, clean APIs (`FastAPI`, `Flask`), and predictable failure modes |

---

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Boazbtw&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github" alt="Boazbtw GitHub Stats" height="165" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Boazbtw&layout=compact&theme=tokyonight&hide_border=true" alt="Boazbtw Top Languages" height="165" />
</p>
