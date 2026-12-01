## Cloud-Native & Container Security Audits

**Expose Real-World Attack Paths with In-Container Assumed-Breach Assessments**

While traditional static scanners have their place, they only evaluate components in isolation. But in complex cloud environments critical breaches rarely stem from a single vulnerability or misconfiguration - they emerge at runtime when multiple minor flaws chain together across layers.

Instead of auditing blueprints in isolation, this methodology tests the live system from the inside out, adopting an attacker's exact runtime perspective:

* **Low-Friction & Safe:** Single open-source Go binary deployed via standard `kubectl`/`docker` (`cp`/`exec`/`debug`) - no `cluster-admin` needed, strictly read-only, in-memory secret redaction, shoulder-watching welcome.
* **Enterprise Scale & Environments:** Scales to 200+ containers; supports distroless, hardened, and air-gapped setups; remote and onsite assessments supported.
* **Real-World Precision:** False-positive filtering and exploit-chain analysis across OS privileges, CRI sockets, network boundaries, and Kubernetes API & RBAC.
* **Actionable Deliverables:** CVSS-scored executive report, copy-paste YAML remediations for devs, findings walkthrough, and follow-up recheck.

*The sample report in this repository demonstrates the structure, depth, and remediation format of such an assessment.*

**[View Sample Report (PDF)](./samples/sample_report.pdf)**

---

### Author & Contact

Created by **Florian Krutzler** — Cloud-Native Security Engineer.  
Open for technical exchange and feedback via [LinkedIn](https://www.linkedin.com/in/florian-krutzler-b546253b9/).
