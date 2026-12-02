## In-Container Assumed-Breach Assessments

**Expose Real-World Attack Paths Your Security Scanner Is Probably Missing**

While traditional static and agent-based scanners have their place, 
they often only inspect blueprints in isolation or wait for incidents to 
happen. In complex cloud environments, critical breaches rarely stem 
from a single flaw - they emerge when minor misconfigurations chain 
together across layers, enabling container escapes, privilege 
escalations, and data exposure. 

This methodology adopts an attacker's exact runtime perspective, focusing on enumeration and living-off-the-land techniques, to uncover these paths before they are exploited. 

* **Low-Friction & Safe:** Single open-source Go binary deployed via standard `kubectl`/`docker` (`cp`/`exec`/`debug`) - no `cluster-admin` needed, strictly read-only, in-memory secret redaction, shoulder-watching welcome.
* **Enterprise Scale & Environments:** Scales to 200+ containers; supports distroless, hardened, and air-gapped setups; remote and onsite assessments supported.
* **Real-World Precision:** False-positive filtering and exploit-chain analysis across OS privileges, CRI sockets, network boundaries, and Kubernetes API & RBAC.
* **Structured Reporting:** CVSS-scored executive report, copy-paste YAML remediations for devs and clear technical walkthroughs.

The sample report in this repository demonstrates the structure, depth, 
and remediation format of such an assessment, showcasing two critical exploit chains:

* **Container escape:** A container running as root combined with a mounted CRI socket.
* **Data exposure:** A pod with excessive RBAC permissions able to read secrets containings password.

Both attacks combine two separate misconfigurations. Static scanners 
would only flag isolated anomalies without seeing their combined 
impact, while agent-based tools only alert once an exploit is already 
underway.

**[View Sample Report (PDF)](./samples/sample_report.pdf)**

---

### Author & Contact

Created by **Florian Krutzler** — Cloud-Native Security Engineer.  
Open for technical exchange and feedback via [LinkedIn](https://www.linkedin.com/in/florian-krutzler-b546253b9/).
